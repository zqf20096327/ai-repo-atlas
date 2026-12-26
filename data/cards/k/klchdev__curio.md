# klchdev/curio

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/klchdev/curio) · [官网](https://curio.klch.dev) · 个人维护

**自托管 Steam 游戏日志应用，基于你写的笔记生成下一步游戏建议**

连接 Steam 库的游戏日志应用：玩家在游玩过程中多次写下短评，每条自动盖上 Steam 实际游玩时长；多条笔记累积成口味画像，据此把未玩的游戏分层排序并给出逐个游戏的深度分析。LLM 调用采用 BYOK——用户自备 Google Gemini/Anthropic/OpenAI 的 key（AES-256-GCM 加密存储），也可走本机 Claude Code/Codex CLI；内置游玩时长追踪器与 MCP server。技术栈为 Astro 6 (SSR) + React 19 + PostgreSQL/Drizzle，支持 Render、Railway 与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于用户自己笔记的口味画像与未玩游戏分层建议
- BYOK 模型密钥：支持 Gemini/Claude/OpenAI 及 Claude Code、Codex CLI
- 内置游玩时长追踪器（30 分钟与 3 分钟双轮询重建游玩历史）
- 内置 MCP server，可将日志接入 Claude 等 MCP 客户端

## 适用场景

- 记录自己玩每款游戏时观点的变化，形成游玩日志
- 按自己的口味给 Steam 库里未玩的游戏分层排序
- 把日志接入 Claude 等 MCP 客户端查询与追加记录
- 用 Docker Compose 自托管一份私人实例

## 场景标签

 · 领域:游戏/个人日志工具

## 证据(README 行号)

> L179: The write-ups, the advice and the verdicts come from a language model, and
> L19: a game. The advice is built on that profile: your unplayed games get sorted into
> L3: **A journal of what you've played that turns into advice on what to play next.**

## 星数曲线

```mermaid
xychart-beta
    title "klchdev/curio 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e4b41f6819fd` · [字段定义](../../DATASET.md)*
