# capawesome-team/skills

⭐ 61 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/capawesome-team/skills) · 组织维护

**给 AI agent 用的 Capacitor/Ionic 开发技能包**

为 AI agent 提供 Capawesome、Capacitor 与 Ionic Framework 交互技能：覆盖跨大版本升级（4→9）、240+ 插件安装配置、Capawesome Cloud 云构建/热更新/应用商店发布、从 Ionic Appflow 与 Capgo 迁移等流程，指令面向机器可执行，附常见错误修复。通过 skills.sh（npx skills add）或 Claude Code 插件市场安装，可按插件粒度安装；技能会检测已接入的官方 MCP Server 并优先使用其文档，离线时回退到内置参考文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能自动检测并优先使用三个官方 MCP Server 的文档，未连接时回退内置参考
- 覆盖 Capacitor 4→9 跨版本升级及配套插件同步升级
- 240+ 官方与社区 Capacitor 插件的安装配置
- 提供从 Ionic Appflow、Ionic Enterprise SDK、Capgo 迁移的技能

## 适用场景

- 让 Claude Code 等 agent 升级 Capacitor 应用大版本
- 通过对话在项目中安装配置 Capacitor 插件
- 配置 Capawesome Cloud 的热更新、原生构建与发布
- 将 Ionic Appflow 应用迁移到 Capawesome Cloud

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent skills for interacting with Capawesome, Capacitor and the Ionic Framework.
> L15: - 🤖 **Agent-optimized**: Every instruction is unambiguous and machine-actionable for AI agents.
> L70: The skills check for the MCP Servers and prefer them for documentation whenever they are connected, falling back to

## 星数曲线

```mermaid
xychart-beta
    title "capawesome-team/skills 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 55 --> 62
    line [56, 58, 59, 60, 61, 61]
```

2026-11-21 56 → 2026-12-20 61（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3f982d7d57f9` · [字段定义](../../DATASET.md)*
