# ai-project-agent

一个遵循 `AGENTS.md` 与 `SKILLS.md` 的 Python 项目模板，支持：

- 项目初始化（Bootstrap）
- 基于规格文件的增量开发
- 标准化质量门禁（ruff + pytest）
- **Harness Engineering 实践**
- 子 Agent 编排和协作
- CI/CD 自动化流水线
- 持续验证和监控
- 安全策略和合规检查

## Quick Start

```bash
python -m venv venv
source venv/bin/activate
pip install -e .[dev]
python -m ai_project_agent
```

## Harness Engineering

本项目集成了 Harness Engineering 最佳实践，为 AI Agent 创建一个受控、安全、高效的工作环境。

### 核心特性

- **子 Agent 编排**：将复杂任务分解为多个专门的子 Agent，实现上下文隔离和高效协作
- **CI/CD 流水线**：自动化构建、测试、部署流程，支持多环境管理
- **持续验证**：部署后持续监控和验证系统状态，确保部署质量
- **安全策略**：自动化安全检查，确保代码和依赖安全
- **智能测试**：Test Intelligence，只运行相关测试，提高效率

### Skills 体系

项目包含以下标准化 Skills：

- `bootstrap`：项目初始化
- `incremental-feature`：增量需求开发
- `bugfix`：缺陷修复
- `review`：代码审查
- `subagent-orchestration`：子 Agent 编排
- `ci-cd-pipeline`：CI/CD 流水线
- `continuous-verification`：持续验证
- `security-policy`：安全策略

详见 [SKILLS.md](SKILLS.md)。

## Development Workflow

1. 在 `specs/` 创建迭代规格（参考 `scripts/new_spec.sh`）。
2. 按 `AGENTS.md` 角色流程实现。
3. 使用相关 Skills 执行任务。
4. 运行质量检查：

```bash
ruff check .
pytest
```

## Directory

- `src/ai_project_agent/`: 主代码
- `tests/`: 单元测试
- `specs/`: 需求规格与验收标准
- `docs/`: 开发规范与架构说明
- `scripts/`: 辅助脚本
- `SKILLS/`: 可复用技能定义
- `.github/workflows/`: CI/CD 配置

## Harness Engineering 实施指南

详见 [docs/harness-engineering.md](docs/harness-engineering.md)。
