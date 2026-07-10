# AI Project Agent Template

基于 Agent 协作协议的项目模板，提供标准化的角色分工、技能系统和质量门禁。

---

## 第一步：拿到发布包后做什么

### 1. 复制到项目根目录

将本模板的全部内容复制到你的项目根目录：

```
your-project/
├── AGENTS.md              ← 已就绪
├── SKILLS.md              ← 已就绪
├── skills/                ← 已就绪（11 个内置 Skill）
├── specs/
│   └── TEMPLATE.md        ← 已就绪
├── docs/                  ← 已就绪
├── scripts/               ← 已就绪
├── src/                   ← 你的项目源代码放这里
├── tests/                 ← 你的测试放这里
├── pyproject.toml         ← 需要修改（见步骤 2）
└── CHANGELOG.md           ← 已就绪
```

### 2. 修改项目配置

编辑 `pyproject.toml`，将 `name` 改为你的项目名：

```toml
[project]
name = "your-project-name"    # ← 改为你的项目名
version = "0.1.0"
```

### 3. 配置质量门禁

编辑 `AGENTS.md` 第 3.1 节，配置你的技术栈对应的检查命令：

```markdown
### 3.1 基础门禁

最低门禁（请根据项目技术栈修改）：

- `ruff check .`              # ← 改为你的代码检查工具
- `pytest`                    # ← 改为你的测试运行命令
```

常见技术栈参考：

| 技术栈 | 代码检查 | 测试运行 |
|--------|---------|---------|
| Python | `ruff check .` | `pytest` |
| JavaScript/TypeScript | `eslint .` | `npm test` |
| Rust | `cargo clippy` | `cargo test` |
| Go | `golangci-lint run` | `go test ./...` |
| Java | `mvn checkstyle:check` | `mvn test` |

### 4. 在 AI IDE 中打开

用支持 Agent 的 IDE 打开项目根目录（推荐 Trae、Cursor 等），Agent 会自动：

1. 读取 `AGENTS.md` → 了解协作协议
2. 扫描 `skills/` 目录 → 加载 11 个内置 Skill
3. 根据你的输入 → 自动匹配触发词 → 执行对应 Skill

### 5. 验证设置

在 AI IDE 中输入以下测试指令，确认 Agent 已正确加载协议：

```
请读取 AGENTS.md，告诉我当前项目有哪些角色和 Skills
```

如果 Agent 能正确列出 4 个角色（planner/builder/reviewer/release）和 11 个 Skills，说明设置成功。

### 6. 开始开发

现在你可以直接告诉 Agent 你要做什么，它会自动走流程：

```
# 示例：开发新功能
"新增一个用户注册功能"

# 示例：修复 Bug
"修复登录页面的表单验证问题"

# 示例：代码审查
"审查 src/ 目录下的最新代码"
```

Agent 会按照 `AGENTS.md` 定义的流程执行：
`planner 拆解任务 → builder 实现 → reviewer 审查 → release 发布`

---

## 目录结构

```
├── AGENTS.md              # Agent 协作协议（核心）
├── SKILLS.md              # Skills 总目录
├── skills/                # 技能定义
│   ├── bootstrap/         # 项目初始化
│   ├── bugfix/            # 缺陷修复
│   ├── incremental-feature/  # 增量需求开发
│   ├── review/            # 代码审查
│   ├── subagent-orchestration/  # 子 Agent 编排
│   ├── ci-cd-pipeline/    # CI/CD 流水线
│   ├── continuous-verification/  # 持续验证
│   ├── security-policy/   # 安全策略
│   ├── business-process/  # 业务流程编排
│   └── impact-analysis/   # 全维度影响分析
├── specs/                 # 需求规格
│   └── TEMPLATE.md        # 规格文件模板
├── docs/                  # 项目文档
├── scripts/               # 辅助脚本
├── src/                   # 项目源代码
├── tests/                 # 测试文件
├── pyproject.toml         # Python 项目配置
└── CHANGELOG.md           # 变更记录
```

## Agent 协作流程

```
planner → builder → reviewer → release
  ↓         ↓          ↓          ↓
需求拆解   代码实现   质量检查   发布管理
```

## 自定义

### 添加新 Skill

在 `skills/` 下创建新目录，包含 `SKILL.md`：

```yaml
---
name: my-skill
description: 技能描述
version: 1.0.0
triggers:
  - 关键词1
  - 关键词2
dependencies: []
---

# 技能正文

执行步骤、验收清单等。
```

### 修改质量门禁

编辑 `AGENTS.md` 第 3.1 节，配置适合你项目技术栈的检查命令。
