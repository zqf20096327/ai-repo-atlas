# pskoett/pmx-canvas

⭐ 34 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/pskoett/pmx-canvas) · [官网](https://www.npmjs.com/package/pmx-canvas) · 个人维护

**与 AI agent 共享的可协作画布：收集证据并整理为 agent 上下文**

一个本地运行的无限画布应用，用户与 agent 在同一块板上添加和编辑笔记、文件、网页、图表、代码 diff 等材料；通过钉选卡片选择喂给 agent 的上下文，agent 把结果作为新卡片放回板上，结论与来源相互链接。通过 MCP（以及遵循 Agent Plugins 1.0 标准的插件）接入 Claude Code、Codex、GitHub Copilot、Amp 等客户端。板子自动保存到项目文件夹的 SQLite 文件，可导出为自包含 HTML。无内置多用户账户。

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

- 用户与 agent 实时共同编辑同一画布，钉选卡片即 agent 上下文
- 通过 MCP 接入 Claude Code/Codex/GitHub Copilot/Amp 等客户端
- 结论链接到来源，源变化时提示需检查的依赖卡片
- 板子保存为本地 .pmx-canvas/canvas.db，可导出自包含 HTML

## 适用场景

- 把散落在聊天和文件中的研究材料汇到一块板上供 agent 使用
- 让 agent 把调研发现整理成板上的卡片供人审查
- 维护带来源链接的知识板并跨会话积累

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: PMX Canvas is a shared board where you and your AI agents collect and present
> L93: PMX Canvas works with Claude Code, Codex, GitHub Copilot, Amp, and other agents
> L94: through MCP, the protocol agents use to call tools. If your agent handled setup

## 星数曲线

```mermaid
xychart-beta
    title "pskoett/pmx-canvas 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-20", "2026-11-28", "2026-12-03", "2026-12-08"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 33, 34, 34]
```

2026-11-08 30 → 2026-12-08 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `da70db58e6f9` · [字段定义](../../DATASET.md)*
