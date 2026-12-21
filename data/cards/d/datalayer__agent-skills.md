# datalayer/agent-skills

⭐ 18 · Python · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/datalayer/agent-skills) · [官网](https://agent-skills.datalayer.tech) · 组织维护

**为 AI agent 提供可复用代码技能创建、管理与执行的 Python 库**

agent-skills 是一个 Python 库，用于创建、管理和执行供 AI agent 使用的可复用技能。技能以 Python 文件形式存在于 skills 目录中，agent 通过列出目录、读取文件发现技能，通过编写 Python 文件创建技能，并通过 import 调用执行和组合技能。提供 SkillDirectory/SkillFile API、SKILL.md 格式支持（YAML frontmatter、resources/references/assets/scripts 子目录）、与 Pydantic AI 的 AgentSkillsToolset 集成、SandboxExecutor 沙箱执行（支持 Kaggle GPU 后端），以及可选的 SkillManager 与 MCP 服务器管理技能。BSD 3-Clause 许可，PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能即 Python 文件：agent 可发现、创建、执行和组合技能
- SKILL.md 格式支持 frontmatter 工具访问策略与可选子目录
- 提供 Pydantic AI AgentSkillsToolset 集成与 SandboxExecutor 沙箱执行
- 可选 SkillManager 与 MCP 服务器支持版本化/数据库存储

## 适用场景

- 让 agent 在运行中积累可复用的工具组合技能
- 以目录或 Python 包形式分发技能给 agent 框架
- 在沙箱后端（含 Kaggle GPU）中执行技能脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Reusable Agent Skills**: Create, manage, and execute reusable code-based tool compositions for AI agents.
> L15: Agent Skills provides a simple and powerful way for AI agents to build their own toolbox. Skills are Python files t
> L22: 1. **Agents discover skills**: By listing the skills directory and reading file contents

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/agent-skills 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-11-22 19 → 2026-12-21 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fc0c7f346c5c` · [字段定义](../../DATASET.md)*
