# pskoett/pmx-canvas

⭐ 35 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pskoett/pmx-canvas) · [官网](https://www.npmjs.com/package/pmx-canvas) · 个人维护

**与 AI agent 共享的画板：整理证据与上下文供 agent 使用**

一个本地运行的无限画布应用，用户与一个或多个 AI agent 在同一板面上实时添加和编辑笔记、文件、网页、图表、代码 diff 等材料；通过钉选卡片筛选喂给 agent 的上下文，将结论与来源链接，agent 可将发现以新卡片形式放回板面。板面保存在项目文件夹的 SQLite 数据库中，支持快照、备份、导出为自包含 HTML。通过 MCP 协议与 Claude Code、Codex、GitHub Copilot、Amp 等 agent 连接；本地使用无需登录，托管板面支持 Box/Bun/Docker 主机与 OIDC 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户与多个 agent 在同一画布实时共同编辑
- 钉选卡片与来源链接机制用于为 agent 策展上下文
- 通过 MCP 与 Claude Code、Codex、Copilot、Amp 等连接
- 板面本地保存于 .pmx-canvas/canvas.db，可导出为自包含 HTML

## 适用场景

- 把分散在聊天与文件里的研究材料汇到一块板面上供 agent 使用
- 让 agent 把工作结果放回板面以便审阅和继续推进
- 向 agent 展示项目概览、决策与待办并请求继续工作

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: PMX Canvas is a shared board where you and your AI agents collect and present
> L93: PMX Canvas works with Claude Code, Codex, GitHub Copilot, Amp, and other agents
> L177: PMX Canvas runs locally and has no built-in multi-user accounts. Connected

## 星数曲线

```mermaid
xychart-beta
    title "pskoett/pmx-canvas 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-25 32 → 2026-12-24 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5558f0127519` · [字段定义](../../DATASET.md)*
