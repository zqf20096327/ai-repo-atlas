# yonatangross/orchestkit

⭐ 327 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供技能、agent 与 hook 的开源插件集**

OrchestKit 是一个 MIT 许可的开源插件（`ork`），为 Claude Code 提供 35 个 skills、30 个 agents 和 10 个 hooks，内容覆盖 FastAPI、React 19、测试、安全、数据库设计等工作流，并打包适配 Cursor、Codex 等 8 个编码 agent 宿主（各宿主能力不同，README 给出实测矩阵）。Hooks 仅做防误操作（密钥、破坏性命令、输出脱敏），本地运行、无网络调用；推荐但捆绑 Context7 等 MCP 服务器。通过 Claude Code 插件市场或 skills.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 skills / 30 agents / 10 hooks，单插件单市场分发
- 支持矩阵实测 9 个宿主（Claude Code、Cursor、Codex、Devin、OpenCode 等）
- 10 个 hook 做防误操作：密钥拒绝、破坏性命令拦截、输出脱敏
- hooks 本地运行，无网络调用、无遥测

## 适用场景

- 让 Claude Code 会话保留项目的栈与编码模式，无需每次重述
- 在编码 agent 中拦截密钥写入与破坏性 shell 命令
- 用 /ork:setup 向导扫描仓库并推荐技能与 MCP 配置
- 通过 review-pr / fix-issue / commit 技能组织交付流程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L34: Pick the host you actually use. Claude Code is the full plugin (skills + agents + hooks). Cursor gets the same `ork
> L107: |** 30 Agents**|Specialized personas (backend-architect, frontend-dev, security-auditor) — route tasks to the righ

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 308 --> 328
    line [309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 325, 327]
```

2026-11-27 309 → 2026-12-26 327（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ee9bea28de65` · [字段定义](../../DATASET.md)*
