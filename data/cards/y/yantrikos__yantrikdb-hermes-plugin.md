# yantrikos/yantrikdb-hermes-plugin

⭐ 103 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供自维护记忆的 YantrikDB 插件**

将 YantrikDB 记忆引擎以 Hermes Agent 插件形式分发：canonical 去重、矛盾追踪、带 why_retrieved 的可解释召回、生命周期 consolidation/forget、自调优召回排序，以及 gap→task→agenda 的自导向维护循环。v0.2.0 起默认进程内嵌入模式，pip 安装即用，无需独立服务器、token 或 GPU；可选 HTTP 后端对接 yantrikdb-server 服务于 HA 集群。用户通过 hermes memory setup 选择 yantrikdb 后端；同引擎另有 MCP server（供 Claude Code/Cursor）与纯 Python 包形态。规则文件 constitution.md 注入优先级高于召回记忆。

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

- 进程内嵌入默认模式：pip 安装即可运行，无服务器/token/GPU
- 矛盾追踪 conflicts() + 可解释召回 why_retrieved
- 自导向循环：识别知识缺口、生成任务并向 agent 提交 agenda（v0.10 起默认开启）
- 签名知识包 mount/unmount 与 owner 命名空间隔离

## 适用场景

- 让长会话编码 agent 的早期约束在压缩后不丢失
- 多人共用同一个 bot 时按用户隔离记忆命名空间
- 7x24 常驻 agent（Pi、Telegram/Discord 网关）按节奏自动整理记忆
- 通过可挂载知识包临时为 agent 注入领域知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein
> L25: hermes memory setup                   # → select "yantrikdb"

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-19", "2026-12-21"]
    y-axis "stars" 96 --> 104
    line [97, 98, 99, 100, 101, 102, 103, 103]
```

2026-11-22 97 → 2026-12-21 103（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `44eabe5c5f80` · [字段定义](../../DATASET.md)*
