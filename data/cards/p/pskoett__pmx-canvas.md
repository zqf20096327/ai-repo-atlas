# pskoett/pmx-canvas

⭐ 35 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pskoett/pmx-canvas) · [官网](https://www.npmjs.com/package/pmx-canvas) · 个人维护

**人机共用画布：与 AI 代理共同收集证据、策展上下文**

一个本地优先的共享画布应用：用户与 AI 代理在同一个无限画布上放置笔记、文件、网页、图表、代码 diff 等材料，通过固定（pin）卡片向代理提供上下文，代理把结果以新卡片写回画布，并可见代理读取与修改记录。通过技能（skill）、Agent Plugins 1.0 插件或 MCP 三种方式接入 Claude Code、Codex、GitHub Copilot、Amp 等代理客户端。看板存于项目文件夹的 SQLite 数据库，支持离线 HTML 导出、自托管实时共享（Docker/Bun、HTTPS 登录、邀请与权限）。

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

- 人机在同一画布实时共同编辑，代理改动可见
- 固定卡片策展代理上下文，结论链接到来源
- 三种代理接入方式：skill、Agent Plugins 1.0 插件、MCP 服务器
- 本地离线使用无账号；支持自托管共享与离线 HTML 导出

## 适用场景

- 为代理整理项目背景材料并固定为上下文
- 让代理把研究结果和图表写回看板供审阅
- 团队通过自托管看板实时协作并邀请代理接入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: the data and evidence behind your work. Curate that material into context for
> L46: - **Work with agents.** Ask one or several agents to add material, track
> L101: first board. Otherwise, install a plugin or configure MCP, the protocol agents

## 星数曲线

```mermaid
xychart-beta
    title "pskoett/pmx-canvas 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-23", "2026-12-26"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-27 32 → 2026-12-26 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `75419e694705` · [字段定义](../../DATASET.md)*
