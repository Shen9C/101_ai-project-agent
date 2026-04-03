# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- 初始化 `AGENTS.md` 与 `SKILLS.md` 协作规范。
- 初始化 Python 项目骨架与最小可运行示例。
- 增加规格模板与创建脚本，支持增量开发流程。
- **Harness Engineering 集成**：
  - 优化 `AGENTS.md`，增加 Skills 集成、工作流编排和质量门禁集成
  - 重构 `SKILLS.md`，遵循 Anthropic Skills 标准格式
  - 创建 8 个标准化 Skills：
    - `bootstrap`：项目初始化，集成 harness engineering 最佳实践
    - `incremental-feature`：增量需求开发
    - `bugfix`：缺陷修复
    - `review`：代码审查
    - `subagent-orchestration`：子 Agent 编排，实现上下文隔离和高效协作
    - `ci-cd-pipeline`：CI/CD 流水线，支持 Test Intelligence 和 OPA 策略
    - `continuous-verification`：持续验证，支持自动回滚
    - `security-policy`：安全策略，集成安全扫描和 OPA 策略
  - 创建 `docs/harness-engineering.md`，提供完整的实施指南
  - 更新 `README.md`，增加 Harness Engineering 特性说明

### Changed

- 优化 Agent 协作协议，增加 Skills 集成支持
- 重构 Skills 文档规范，遵循 Anthropic Skills 标准
- 增强质量门禁，支持 Skill 级别的质量检查
