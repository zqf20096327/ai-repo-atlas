# lufox-digital/agent-rules-skill

⭐ 96 · Shell · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/lufox-digital/agent-rules-skill) · 组织维护

**为开发者生成符合 agents.md 规范的 AGENTS.md 文件的 Skill**

以 Agent Skills 格式打包的技能，用于生成与维护面向 AI 编码 agent 的 AGENTS.md 上下文文件，遵循 agents.md 规范。功能包括约 30 行的精简根文件、按子系统自动创建作用域文件、从 Makefile/package.json/composer.json/go.mod 自动提取命令、支持 Go/PHP/TypeScript/Python/混合项目的模板、幂等更新与带时间戳的托管头标记。可通过 Claude Code 插件市场、skills 目录、npx、release 包、git clone、Composer 或 npm 安装，兼容多种支持 Agent Skills 的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Makefile/package.json/composer.json/go.mod 自动提取命令
- 支持 Go/PHP/TypeScript/Python 及混合项目的模板与子系统检测
- 幂等更新，保留现有结构并刷新内容
- 提供 Marketplace、npx、Composer、npm 等多种安装途径

## 适用场景

- 为项目生成引导 AI 编码 agent 的上下文文件
- 为前后端等各子系统分别创建作用域 AGENTS.md
- 项目结构变化后刷新已有的 AGENTS.md 内容

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Lufox AI skill for generating and maintaining AGENTS.md files following the agents.md specification.
> L13: 2. **Agent Skills** - How this skill is packaged and distributed. A portable format for procedural knowledge that w

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/agent-rules-skill 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-12-05 94 → 2026-12-26 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0c7e90e03f9a` · [字段定义](../../DATASET.md)*
