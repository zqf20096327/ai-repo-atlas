# yantrikos/yantrikdb-hermes-plugin

⭐ 103 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供自维护记忆的 YantrikDB 插件**

以独立插件形式发布的 YantrikDB 记忆引擎，作为 NousResearch Hermes Agent 的 memory provider：提供去重规范化、矛盾追踪、带 why_retrieved 原因的可解释召回、自调优排序与主动清理。v0.2.0 起默认进程内嵌入模式，pip 安装即可、无需独立服务端与 GPU；支持 HTTP 后端用于 HA 集群。本仓库即规范分发渠道，上游维护者建议新 memory provider 以独立插件形式存在。含 gap→task→agenda 的自导向循环与带签名的可挂载知识包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 矛盾追踪（conflicts()/resolve_conflict()）与逐条 why_retrieved 可解释召回
- 进程内嵌入模式默认，pip 安装即用、无服务端/token/GPU
- 自导向循环：记忆自行发现缺口、排队任务、向 agent 递交 agenda（v0.10.0 起默认开启）
- 签名知识包（pack）挂载/卸载，以及多 agent 共享命名空间与只读 fleet view

## 适用场景

- 让长会话 agent 的约束在上下文压缩时不丢失
- 多人共用一个 bot 时按 owner 隔离各自的记忆命名空间
- 24/7 运行的 Telegram/Discord agent 按节奏自动执行记忆整合
- 以只读方式观测一支 agent 舰队的活动与任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L30: Not using Hermes? The same engine ships as an MCP server (yantrikdb-mcp) for Claude Code, Cursor, and other MCP-cap

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-19", "2026-12-23"]
    y-axis "stars" 96 --> 104
    line [97, 98, 99, 100, 101, 102, 103, 103]
```

2026-11-24 97 → 2026-12-23 103（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ccc7dfc950a4` · [字段定义](../../DATASET.md)*
