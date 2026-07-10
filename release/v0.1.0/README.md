# AI Project Agent Template

基于 Agent 协作协议的项目模板，提供标准化的角色分工、技能系统和质量门禁。

## 快速开始

1. 将本模板复制到你的项目根目录
2. 根据项目需求修改 `AGENTS.md` 中的基础门禁配置
3. 在 `skills/` 目录下创建项目专属的 Skills
4. 开始开发，Agent 会自动匹配和执行相关 Skills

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
│   └── security-policy/   # 安全策略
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
