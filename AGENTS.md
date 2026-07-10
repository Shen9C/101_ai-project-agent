# AGENTS

本文件定义项目中的 Agent 协作协议，所有开发任务默认遵循本约定。

## 1. 角色定义

### 1.1 核心角色

- `planner`: 负责需求拆解、迭代范围定义、风险清单、技能（Skills）选择与编排、全维度影响分析。
- `builder`: 负责实现代码与重构，遵循选定的 Skills 规范。
- `reviewer`: 负责质量检查、测试策略、回归风险评估、Skills 验证。
- `release`: 负责变更记录、版本号与发布检查、Skills 版本管理。

### 1.2 角色协作模式

同一次迭代可以由一个人扮演多个角色，但执行顺序必须保持：
`planner -> builder -> reviewer -> release`。

### 1.3 Skills 集成

- Agent 通过加载 `SKILLS/` 目录下的技能来增强能力
- 每个 Skill 包含标准化的 `SKILL.md` 文件（YAML frontmatter + Markdown 正文）
- Agent 根据任务类型自动发现和加载相关 Skills
- Skills 可以包含可执行脚本（`scripts/`）、参考资料（`references/`）和资源文件（`assets/`）

### 1.4 Skills 触发词汇

Agent 根据任务描述中的关键词自动匹配相关 Skills，触发词汇映射如下：

| Skill | 触发词汇 |
|-------|----------|
| `bootstrap` | 新项目、初始化、bootstrap、setup |
| `project-init` | 初始化项目、项目背景、新建项目、项目配置、开始新项目 |
| `bugfix` | 修复、bugfix、缺陷、问题 |
| `incremental-feature` | 新功能、功能开发、增量开发、feature |
| `review` | 审查、review、代码检查、质量检查 |
| `ci-cd-pipeline` | CI/CD、流水线、自动化部署、持续集成 |
| `continuous-verification` | 持续验证、部署验证、监控、健康检查 |
| `security-policy` | 安全策略、安全检查、合规、访问控制 |
| `subagent-orchestration` | 子 Agent、编排、协作、分解任务 |
| `business-process` | 业务流程、工作流、流程编排、业务处理 |
| `impact-analysis` | 影响分析、全维度评估、适配检查、风险评估 |

## 2. 迭代流程·

### 2.1 标准开发流程

每次增量开发按以下步骤执行：

1. 在 `specs/` 新建需求文件：`YYYYMMDD-<feature>.md`
2. 在需求文件内写明：背景、目标、范围、验收标准、风险。
3. 由 `planner` 执行全维度影响分析（加载 `impact-analysis` Skill），评估数据模型、API、安全、性能、CI/CD、监控、文档、业务流程、配置、向后兼容等维度的适配需求。
4. 由 `planner` 产出任务清单（可直接放在需求文件内），并识别所需的 Skills。
5. 由 `builder` 加载相关 Skills，实现并补充测试。
6. 由 `reviewer` 运行质量检查，验证 Skills 的正确使用，并记录结论。
7. 由 `release` 更新 `CHANGELOG.md`，更新 Skills 版本信息。

### 2.2 Skills 工作流编排

对于复杂任务，使用顺序工作流编排：

1. **技能发现**: Agent 根据任务描述自动匹配 `SKILLS/` 目录中的相关技能
2. **技能加载**: 加载匹配技能的 `SKILL.md` 及相关资源（`scripts/`、`references/`、`assets/`）
3. **技能执行**: 按照 Skill 中定义的工作流步骤执行任务
4. **技能验证**: 运行 Skill 中定义的验收清单
5. **技能反馈**: 记录执行结果，用于后续优化

### 2.3 质量门禁集成

质量门禁通过 Skills 中的定义来执行：
- 每个 Skill 在 `SKILL.md` 中定义自己的质量检查步骤
- Agent 自动执行相关 Skill 的验证流程
- 所有 Skills 的质量检查结果汇总到整体质量报告

## 3. 质量门禁

### 3.1 基础门禁

最低门禁：

- `ruff check .`
- `pytest`

### 3.2 Skill 级别门禁

每个 Skill 在 `SKILL.md` 中定义自己的质量检查步骤，例如：
- 代码风格检查
- 单元测试覆盖率
- 集成测试
- 性能基准测试
- 安全扫描

### 3.3 门禁执行

- Agent 自动执行相关 Skill 的验证流程
- 所有 Skills 的质量检查结果汇总到整体质量报告
- 如需新增门禁，在对应 Skill 的 `SKILL.md` 中声明并同步到 CI

## 4. 文档约束

### 4.1 项目文档

- 架构或行为变化必须更新 `README.md`。
- 新增开发规则必须更新本文件或 `SKILLS.md`。
- 需求与实现必须能互相追溯（通过规格文件名与变更说明关联）。

### 4.2 Skills 文档规范

每个 Skill 必须遵循以下文档结构：

```
skill-name/
├── SKILL.md          # 必需：YAML frontmatter + Markdown 正文
├── scripts/          # 可选：可执行代码
├── references/       # 可选：文档参考资料
├── assets/           # 可选：模板、资源文件
└── LICENSE.txt       # 可选：许可证文件
```

`SKILL.md` 必须包含：
- **YAML frontmatter**: `name`、`description`（必需），以及其他元数据
- **Markdown 正文**: 技能描述、使用场景、执行步骤、验收清单
- **版本信息**: 使用语义化版本号
- **变更记录**: 记录技能的演进历史

## 5. 任务完成定义（DoD）

任务完成必须同时满足：

### 5.1 功能要求
- 功能满足规格验收标准。
- 测试与静态检查通过。
- 更新变更记录与必要文档。
- 若有技术债，明确记录在规格文件"后续工作"中。

### 5.2 Skills 要求
- 使用的 Skills 已正确加载和执行。
- Skill 的验收清单全部通过。
- 新增或修改的 Skills 符合文档规范。
- Skills 的版本信息已更新。

### 5.3 质量要求
- 所有质量门禁（基础 + Skill 级别）通过。
- 代码审查完成且无阻塞性问题。
- 回归测试通过，无已知回归风险。

### 5.4 文档要求
- 相关文档（README.md、SKILLS.md、CHANGELOG.md）已更新。
- Skills 的使用说明和示例已完善。
- 技术决策和设计变更已记录。

## 6. Agent 运行时

本项目使用 **Trae IDE** 作为 Agent 运行时，AGENTS.md + SKILL.md 即为协议层。

### 6.1 运行时能力映射

| Agent 范式 | Trae 内置能力 | 本项目协议层 |
|------------|--------------|-------------|
| ReAct（行动） | Read/Write/RunCommand/Grep/Glob 工具 | SKILL.md 执行步骤定义 |
| Planner-Executor（规划） | TodoWrite + Task 工具 | AGENTS.md 迭代流程 |
| Multi-Agent（协作） | Task 子代理并行 | AGENTS.md 角色协作模式 |

### 6.2 执行流程

1. **Skill 匹配**：Trae 读取 AGENTS.md 触发词映射表，自动加载匹配的 SKILL.md
2. **任务拆解**：按 AGENTS.md 2.1 标准开发流程，由 planner 角色拆解任务
3. **并行判断**：识别可并行执行的子任务组，使用 Task 工具分派
4. **执行**：按 SKILL.md 定义的执行步骤，使用 Trae 内置工具执行
5. **聚合**：汇总各 Agent 结果，生成最终输出

### 6.3 扩展说明

如需脱离 Trae 独立运行（CLI/Web 服务），可参考 `specs/20260710-agent-framework.md` 中的 echo-agent 方案构建独立运行时。
