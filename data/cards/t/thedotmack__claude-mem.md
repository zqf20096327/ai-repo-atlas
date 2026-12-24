# thedotmack/claude-mem

⭐ 123,959 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**给编程 agent 跨会话记忆：捕获-压缩-回注入上下文**

Claude-Mem 是一个为编程 agent 提供持久化跨会话记忆的工具：在 agent 工作时由第二个 agent 记录观察，用 AI 压缩，并在后续会话按需回注相关上下文。本地记忆存储于 ~/.claude-mem，通过本地 worker 或托管 MCP 端点对外提供；本地 stdio 接入无需云端账号或 API key。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ agent，部分 agent（Copilot CLI、Goose、Roo Code、Warp、Zed、Amp）仅支持记忆搜索、不记录会话。通过 npx 安装器或 Claude Code 插件市场安装，Cloud Sync 为 30 天试用后 $12/月的可选付费功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,265 位贡献者
- 涨星:近 1 天 **+217**(自 20261016 起算)
- 安装:npm 包 `claude-mem` 月下载 64,341
- 平台:— · 协议:MCP

## 能力要点

- 第二个 agent 边观察边记录，按需回注上下文而非全量注入
- 本地 stdio MCP 接入无需云端账号或 API key
- 一份记忆同时服务多个 agent 与 MCP 客户端（Dify、n8n、Vercel AI SDK 等集成）
- 提供 OpenClaw 网关一键安装与零依赖的 Claude-Mem Lite 插件

## 适用场景

- 让编程 agent 在新会话延续上次会话的决策与修复记录
- 多个 agent 工具共享同一份项目记忆
- 团队跨设备同步 agent 会话记忆（Cloud Sync）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L46:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L105:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: Coming from another agent, workflow tool, or SDK? Every integration below talks to the same Claude-Mem memory — ei

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 118866 --> 124422
    line [119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959]
```

2026-11-25 119,329 → 2026-12-24 123,959（+4,630）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `39c6f62b9112` · [字段定义](../../DATASET.md)*
