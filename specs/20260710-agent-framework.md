# Agent Framework 架构设计（参考方案）

> **状态**: 参考文档（非当前实现路径）
>
> 经评估，Trae IDE 已内置 ReAct + Planner-Executor + Multi-Agent 能力，
> 当前项目采用 **AGENTS.md + SKILL.md 协议层** 方案，以 Trae 作为 Agent 运行时。
>
> 本文件保留作为未来构建独立运行时（CLI/Web 服务）的参考。

## 背景

当前项目已完成文档协议层（AGENTS.md、SKILL.md、10 个 Skills），但缺少运行时代码。LLM 存在三个先天短板：

1. **不会行动** → 需要 ReAct 引擎（Thought-Action-Observation 循环）
2. **不会规划** → 需要 Planner-Executor 引擎（任务拆解 + DAG 调度）
3. **不会协作** → 需要 Multi-Agent 引擎（多角色并行 + 结果聚合）

本 spec 基于 [echo-agent](https://docs.rs/echo_agent/0.2.0/echo_agent/) 构建，它是一个生产级 Rust Agent 框架，内置了 ReAct + Plan-Execute + SubAgent + DAG 工作流 + 沙箱安全，与本项目的三大范式需求高度匹配。

技术选型：**Rust + echo-agent**（非 Python），原因：
- 编译时内存安全，无 GC 停顿
- 多 Agent 并发时真正的并行执行
- 可编译为单二进制部署
- echo-agent 已内置三大范式所需的核心能力

## 目标

构建一个基于 echo-agent 的 Agent 编排框架，实现：

1. 用户输入 → 自动匹配 Skill → 拆解任务 → ReAct 执行 → Multi-Agent 协作 → 输出结果
2. 通过 AGENTS.md 协议驱动，AI Agent 读取协议后自动发现并使用 `agents/` 中的工具
3. 框架可复用，不依赖特定项目的 `src/` 代码

## 范围

### In scope

- `agents/` - Rust crate，基于 echo-agent 构建
  - SKILL.md 解析器（YAML frontmatter）
  - 触发词匹配器
  - 编排引擎（Orchestrator）
  - 基础工具集（文件操作、命令执行）
- AGENTS.md 工具发现协议更新
- Cargo.toml 项目配置

### Out of scope

- echo-agent 本身的修改（作为外部依赖引入）
- `src/` 目录的项目代码
- 生产环境部署（当前仅支持本地执行）
- 向量数据库集成（后续扩展）

## 验收标准

1. AI Agent 读取 AGENTS.md 后能自动发现 `agents/` 目录下的工具
2. `cargo build` 编译通过，无 clippy 警告
3. 用户输入能触发对应 Skill 的匹配和加载
4. 能通过 echo-agent 的 ReAct 引擎执行工具调用
5. 能通过 echo-agent 的 SubAgent 实现多 Agent 协作
6. 能通过 echo-agent 的 PlanExecute 实现任务拆解和执行
7. 所有执行过程可通过 echo-agent 的事件系统追踪

## 架构设计

### echo-agent 三大范式映射

```
LLM 短板          echo-agent 能力              本项目封装
───────────────────────────────────────────────────────────
不会行动    →    ReactAgent + #[tool]    →    agents/tools/
不会规划    →    PlanExecuteAgent        →    agents/orchestrator/
不会协作    →    SubAgent + Handoff      →    agents/multi_agent/
```

### echo-agent 核心概念到本项目的映射

| echo-agent 概念 | 本项目用途 |
|-----------------|-----------|
| `Agent` trait | 所有角色（planner/builder/reviewer）的统一接口 |
| `ReactAgent` | ReAct 循环执行单个子任务 |
| `PlanExecuteAgent` | 任务拆解 + 按 DAG 执行 |
| `SubAgent` | 多 Agent 并行协作（影响分析） |
| `#[tool]` macro | 定义文件操作、命令执行等工具 |
| `AgentEvent` | 执行过程的事件流（追踪/日志） |
| `Memory` | 上下文总线（Agent 间共享状态） |
| `Workflow (DAG)` | 任务依赖关系编排 |
| `Sandbox` | 安全执行环境（沙箱隔离） |

### 目录结构

```
agents/
├── Cargo.toml                    # Rust 项目配置
├── src/
│   ├── lib.rs                    # crate 入口
│   ├── skill/
│   │   ├── mod.rs
│   │   ├── loader.rs             # SKILL.md YAML frontmatter 解析
│   │   └── matcher.rs            # 触发词匹配器
│   ├── tools/
│   │   ├── mod.rs
│   │   ├── file_ops.rs           # 文件读写工具 (#[tool])
│   │   ├── shell_exec.rs         # 命令行执行工具 (#[tool])
│   │   └── read_file.rs          # 文件读取工具 (#[tool])
│   ├── agents/
│   │   ├── mod.rs
│   │   ├── planner_agent.rs      # Planner 角色 Agent
│   │   ├── builder_agent.rs      # Builder 角色 Agent
│   │   ├── reviewer_agent.rs     # Reviewer 角色 Agent
│   │   ├── release_agent.rs      # Release 角色 Agent
│   │   └── impact_agent.rs       # 影响分析 Agent（Multi-Agent）
│   └── orchestrator.rs           # 编排引擎：统一调度
└── examples/
    └── demo.rs                   # 演示程序
```

### 核心实现

#### 1. Skill 加载器

```rust
use serde::Deserialize;

/// SKILL.md 的 YAML frontmatter 结构
#[derive(Debug, Deserialize)]
pub struct SkillFrontmatter {
    pub name: String,
    pub description: String,
    pub version: Option<String>,
    pub tags: Option<Vec<String>>,
    pub triggers: Option<Vec<String>>,
    pub dependencies: Option<Vec<String>>,
}

/// 加载并解析单个 SKILL.md
pub fn load_skill(path: &Path) -> anyhow::Result<Skill> {
    let content = std::fs::read_to_string(path)?;
    let (frontmatter, _body) = parse_frontmatter(&content)?;
    Ok(Skill { path: path.clone(), frontmatter })
}

/// 扫描 skills/ 目录，加载所有 Skill
pub fn load_all_skills(skills_dir: &Path) -> anyhow::Result<Vec<Skill>> { ... }
```

#### 2. 触发词匹配器

```rust
/// 根据用户输入匹配相关 Skills
pub fn match_skills(input: &str, skills: &[Skill]) -> Vec<MatchedSkill> {
    let mut matches: Vec<MatchedSkill> = skills.iter()
        .filter_map(|skill| {
            let score = skill.frontmatter.triggers.as_ref()
                .map(|triggers| triggers.iter()
                    .filter(|t| input.contains(t.as_str()))
                    .count())
                .unwrap_or(0);
            if score > 0 {
                Some(MatchedSkill { skill, score })
            } else {
                None
            }
        })
        .collect();
    matches.sort_by(|a, b| b.score.cmp(&a.score));
    matches
}
```

#### 3. 编排引擎（基于 echo-agent）

```rust
use echo_agent::prelude::*;

/// 编排引擎：统一调度三大范式
pub struct Orchestrator {
    planner: PlanExecuteAgent,
    executor: ReactAgent,
    impact_team: SubAgentTeam,
    skills: Vec<Skill>,
}

impl Orchestrator {
    /// 完整流程：Skill 匹配 → 任务拆解 → 执行
    pub async fn run(&self, user_input: &str) -> anyhow::Result<OrchestratorResult> {
        // Step 1: Skill 匹配
        let matched = match_skills(user_input, &self.skills);

        // Step 2: 任务拆解（Planner-Executor）
        let plan = self.planner.execute(&format!(
            "根据以下 Skills 拆解任务: {:?}\n用户需求: {}",
            matched.iter().map(|m| &m.skill.frontmatter.name).collect::<Vec<_>>(),
            user_input
        )).await?;

        // Step 3: 执行（ReAct 循环）
        let result = self.executor.execute(&plan).await?;

        Ok(OrchestratorResult { plan, output: result })
    }

    /// 多维度影响分析（Multi-Agent）
    pub async fn run_impact_analysis(&self, task: &str) -> anyhow::Result<ImpactReport> {
        // SubAgent 并行执行各维度分析
        let results = self.impact_team.execute(task).await?;
        aggregate_results(results)
    }
}
```

#### 4. 角色 Agent 定义

```rust
use echo_agent::prelude::*;

/// Planner Agent - 任务拆解
pub fn build_planner_agent(model: &str) -> anyhow::Result<ReactAgent> {
    ReactAgentBuilder::new()
        .model(model)
        .system_prompt(concat!(
            "你是 Planner Agent。职责：",
            "1. 分析用户需求\n",
            "2. 匹配相关 Skills\n",
            "3. 将任务拆解为子任务 DAG\n",
            "4. 确定执行顺序和依赖关系\n",
            "5. 分配给合适的 Agent 执行"
        ))
        .tools(vec![
            Arc::new(LoadSkillTool),
            Arc::new(MatchTriggerTool),
        ])
        .build()
}

/// Builder Agent - 代码实现
pub fn build_builder_agent(model: &str) -> anyhow::Result<ReactAgent> {
    ReactAgentBuilder::new()
        .model(model)
        .system_prompt(concat!(
            "你是 Builder Agent。职责：",
            "1. 根据任务描述实现代码\n",
            "2. 遵循 Skills 中定义的规范\n",
            "3. 编写单元测试\n",
            "4. 更新相关文档"
        ))
        .tools(vec![
            Arc::new(ReadFileTool),
            Arc::new(WriteFileTool),
            Arc::new(ShellExecTool),
        ])
        .build()
}

/// Impact Analysis Agent - 多维度影响分析（Multi-Agent 场景）
pub fn build_impact_team(model: &str) -> anyhow::Result<SubAgentTeam> {
    let data_agent = ReactAgentBuilder::new()
        .model(model)
        .system_prompt("分析数据模型维度的影响...")
        .build()?;

    let api_agent = ReactAgentBuilder::new()
        .model(model)
        .system_prompt("分析 API 接口维度的影响...")
        .build()?;

    let security_agent = ReactAgentBuilder::new()
        .model(model)
        .system_prompt("分析安全策略维度的影响...")
        .build()?;

    // ... 更多维度 Agent

    SubAgentTeam::builder("impact_analysis")
        .agent(data_agent)
        .agent(api_agent)
        .agent(security_agent)
        .aggregator(ImpactAggregator)
        .build()
}
```

#### 5. 工具定义（基于 echo-agent #[tool]）

```rust
use echo_agent::{tool, ToolResult};

/// 读取文件
#[tool(name = "read_file", description = "读取指定路径的文件内容")]
async fn read_file(path: String) -> anyhow::Result<ToolResult> {
    let content = tokio::fs::read_to_string(&path).await?;
    Ok(ToolResult::success(content))
}

/// 写入文件
#[tool(name = "write_file", description = "将内容写入指定路径的文件")]
async fn write_file(path: String, content: String) -> anyhow::Result<ToolResult> {
    tokio::fs::write(&path, &content).await?;
    Ok(ToolResult::success(format!("已写入: {}", path)))
}

/// 执行 shell 命令（沙箱内）
#[tool(name = "shell_exec", description = "在沙箱内执行 shell 命令")]
async fn shell_exec(command: String) -> anyhow::Result<ToolResult> {
    // echo-agent 的 Sandbox 功能确保安全执行
    let output = tokio::process::Command::new("sh")
        .arg("-c")
        .arg(&command)
        .output()
        .await?;
    Ok(ToolResult::success(String::from_utf8_lossy(&output.stdout)))
}
```

### 数据流

```
User Input: "新增用户注册功能"
     │
     ↓
┌─ Step 1: Skill Matching (skill/matcher.rs) ──┐
│  输入: "新增用户注册功能"                       │
│  匹配: incremental-feature (触发词: "新功能")  │
│  依赖: impact-analysis (dependencies 字段)     │
│  输出: [impact-analysis, incremental-feature]  │
└───────────────────────────────────────────────┘
     │
     ↓
┌─ Step 2: Task Decomposition ──────────────────┐
│  echo-agent PlanExecuteAgent                   │
│                                                │
│  [需求分析]→[影响分析]→[模型设计]→[API设计]      │
│       →[代码实现]→[测试]→[审查]→[发布]          │
└───────────────────────────────────────────────┘
     │
     ↓
┌─ Step 3: Execution ──────────────────────────┐
│  单 Agent: echo-agent ReactAgent 循环执行      │
│  多 Agent: echo-agent SubAgentTeam 并行执行    │
│  工具调用: #[tool] 宏定义的工具集               │
│  安全隔离: echo-agent Sandbox                  │
└───────────────────────────────────────────────┘
     │
     ↓
┌─ Step 4: Result Aggregation ─────────────────┐
│  echo-agent AgentEvent 事件流                  │
│  合并所有 Agent 结果                           │
│  生成最终输出                                   │
└───────────────────────────────────────────────┘
```

### AGENTS.md 协议扩展

在 AGENTS.md 中新增 "工具发现" 协议段：

```markdown
## 6. 工具发现

### 6.1 工具加载

Agent 在读取本协议后，应自动发现并加载 `agents/` 目录下的工具：

1. 扫描 `agents/` 目录结构
2. 运行 `cargo build --release` 编译 Agent 框架
3. 通过 `agents/` crate 的公开 API 加载 Skill 和工具
4. 注册可用工具到 echo-agent 的 Tool Registry

### 6.2 工具映射

| 工具模块 | 功能 | 对应 Skill | echo-agent 能力 |
|----------|------|-----------|----------------|
| `agents/skill/` | SKILL.md 解析 + 触发词匹配 | 技能发现 | 自定义工具 |
| `agents/tools/` | 文件操作、命令执行 | 执行层 | `#[tool]` 宏 |
| `agents/agents/` | 角色 Agent 定义 | 角色分配 | `ReactAgent` |
| `agents/orchestrator.rs` | 编排引擎 | 流程控制 | `PlanExecuteAgent` + `SubAgentTeam` |
```

## 任务拆解

1. 创建 `agents/` 目录结构和 `Cargo.toml`
2. 配置 echo-agent 依赖
3. 实现 `agents/src/skill/loader.rs`（SKILL.md 解析器）
4. 实现 `agents/src/skill/matcher.rs`（触发词匹配器）
5. 实现 `agents/src/tools/`（文件操作、命令执行工具）
6. 实现 `agents/src/agents/`（角色 Agent 定义）
7. 实现 `agents/src/orchestrator.rs`（编排引擎）
8. 实现 `agents/examples/demo.rs`（演示程序）
9. 更新 AGENTS.md 添加工具发现协议
10. 编写单元测试
11. 确保 `cargo build` 和 `cargo test` 通过

## 风险与回滚

| 风险 | 应对 |
|------|------|
| echo-agent 版本不稳定 | 锁定版本 0.2.0，定期评估升级 |
| Rust 编译环境配置 | 文档化安装步骤，提供 Docker 镜像 |
| LLM API 未配置 | echo-agent 支持 mock 和本地模型（Ollama） |
| 任务 DAG 过深 | 设置最大深度限制（10 层） |
| ReAct 循环超时 | echo-agent 内置 max_iterations 控制 |
| Agent 间死锁 | echo-agent SubAgent 内置超时机制 |
| 代码质量 | cargo clippy + cargo test + cargo fmt |

回滚方案：删除 `agents/` 目录，恢复 AGENTS.md 到变更前版本。

## 后续工作

- 支持更多 LLM 提供商（当前 echo-agent 已支持 OpenAI/Anthropic/Gemini/Ollama 等）
- 支持 MCP 协议集成
- 支持 Agent 记忆和上下文持久化
- 支持 Skill 执行反馈机制
- 支持性能监控和指标收集
- 支持 A2A（Agent-to-Agent）协议
