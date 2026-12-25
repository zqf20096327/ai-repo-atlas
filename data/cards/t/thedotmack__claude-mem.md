# thedotmack/claude-mem

⭐ 124,039 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 agent 提供跨会话持久记忆的插件与运行时**

在编码 agent（Claude Code、Codex、Cursor、OpenCode 等 13+ 个）旁运行第二个记录 agent：会话期间持续记录观察，用 AI 压缩后存入本地 ~/.claude-mem（SQLite），下一会话注入相关上下文索引、按需拉取细节。通过 npx 安装器自动发现并配置本机 agent，也提供 MCP server（本地 stdio 或托管 https://cmem.ai/api/mcp）供任意客户端接入；部分 agent（Copilot CLI、Goose、Roo Code、Warp、Zed、Amp）仅支持记忆搜索、不记录会话。云同步为 30 天试用后 $12/月的可选服务，遥测与自动更新均可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,265 位贡献者
- 涨星:近 1 天 **+217**(自 20261016 起算)
- 安装:npm 包 `claude-mem` 月下载 64,341
- 平台:— · 协议:MCP

## 能力要点

- 旁路记录 agent 自动捕获会话观察并用 AI 压缩
- 本地记忆存储于 ~/.claude-mem，云同步为可选付费服务
- MCP server 双模式接入：本地 stdio（无云账号/API key）或托管 HTTP
- 为 OpenClaw 网关提供 Lite 插件（零运行时依赖）与完整安装脚本两种方式

## 适用场景

- 让 Claude Code 在新会话中延续上个会话的决策与修复记录
- 通过 MCP 把跨会话记忆接入任意客户端
- 在 OpenClaw 网关上挂载持久记忆插件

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 119333 --> 124466
    line [119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959, 124039]
```

2026-11-26 119,760 → 2026-12-25 124,039（+4,279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `72a3731939ed` · [字段定义](../../DATASET.md)*
