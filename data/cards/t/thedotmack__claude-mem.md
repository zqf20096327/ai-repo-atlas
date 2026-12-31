# thedotmack/claude-mem

⭐ 124,656 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**给编码 Agent 提供跨会话持久记忆的插件与运行时**

Claude-Mem 在编码 Agent（Claude Code、Codex、OpenCode 等 11+ 个）旁运行一个记录型 Agent：会话期间捕获观察记录，用 AI 压缩，下个会话注入相关上下文索引、按需拉取细节。本地记忆存于 ~/.claude-mem，可选 Cloud Sync（30 天试用后 $12/月）。通过 npx 安装器或 Claude Code 插件市场接入，部分 Agent 仅支持记忆搜索、不记录会话。npm 全局安装只装 SDK，不含钩子与 worker 服务。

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

- 旁路记录 Agent 捕获会话观察并压缩为下会话上下文索引
- 本地 stdio MCP 服务器无需云账号或 API key
- 托管端点 cmem.ai/api/mcp 支持 OAuth 2.1 PKCE 接入
- 提供 Claude-Mem Lite 零依赖 OpenClaw 插件（决策召回/遗忘/导出工具）

## 适用场景

- 让编码 Agent 新会话带着上一会话的项目上下文继续工作
- 通过 MCP 协议为任意客户端接入统一记忆存储
- 在 OpenClaw 网关上为多 Agent 部署持久记忆插件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L109:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L219: Coming from another agent, workflow tool, or SDK? Every integration below talks to the same Claude-Mem memory — ei

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 120580 --> 125026
    line [120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959, 124039, 124130, 124224, 124314, 124544, 124656]
```

2026-12-02 120,950 → 2026-12-31 124,656（+3,706）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `37624441d1c3` · [字段定义](../../DATASET.md)*
