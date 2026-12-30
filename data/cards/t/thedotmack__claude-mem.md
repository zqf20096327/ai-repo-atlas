# thedotmack/claude-mem

⭐ 124,544 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编程 agent 提供跨会话持久记忆的插件/服务**

在用户使用的编码 agent 旁边运行一个记录型 agent：会话期间持续记录观察，用 AI 压缩后存入本地 ~/.claude-mem，下次会话注入相关上下文。支持通过 npx 安装器同时接入 13+ 个 agent（Claude Code、Codex、OpenCode 等），另提供本地 stdio 与 cmem.ai 托管的 MCP 服务供任意 MCP 客户端接入；部分客户端仅支持记忆搜索、不记录会话。云同步为 30 天试用后 $12/月的付费功能，遥测与自动更新可用环境变量关闭。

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

- 旁路记录 agent 捕获会话并 AI 压缩，下次会话注入上下文索引
- 一个 npx 安装器发现并接入机器上多个 agent（Claude Code/Codex/OpenCode 等 13+）
- 提供本地 stdio MCP 服务器与 cmem.ai 托管 MCP 端点两种接入方式
- 数据默认存本地 ~/.claude-mem，云同步与遥测均为可选

## 适用场景

- 让 Claude Code 等编程 agent 在新会话延续之前会话的工作记忆
- 通过 MCP 在任意客户端共享同一份 agent 记忆
- 多设备间同步 agent 记忆（云同步）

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 120256 --> 124933
    line [120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959, 124039, 124130, 124224, 124314, 124544]
```

2026-12-01 120,645 → 2026-12-30 124,544（+3,899）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6153d1fa8d53` · [字段定义](../../DATASET.md)*
