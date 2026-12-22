# BitterSecurity/Decepticon

⭐ 21,807 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**面向红队的自主渗透测试 AI Agent（终端 CLI）**

Decepticon 是一个开源的自主红队 Agent，以终端 CLI 形式提供，执行侦察、利用、提权、横向移动、C2 等攻击链。机制上由 16 个按杀伤链阶段划分的专家 agent 组成，每个目标使用独立上下文窗口；所有命令在专用 Kali Linux 沙箱网络中通过持久 tmux 会话运行，并经 LangGraph 编排，发现结果持久化到 Neo4j 知识图谱。使用需运营商批准的目标与 RoE；附 SDK（pip）供二次开发，并可通过 MCP 服务器接入 Claude Code/Codex。附 XBOW 基准自报成绩 102/104。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个按杀伤链阶段组织的专家 agent，每目标独立上下文窗口
- 命令在 Kali 沙箱专用网络内持久 tmux 会话中执行
- 基于凭据的分层模型回退链（eco/max/test 配置档）
- 提供 MCP 服务器接入 Claude Code/Codex，及 PyPI 客户端 SDK

## 适用场景

- 在授权范围内自动化执行红队攻击链演练
- 以知识图谱方式持久化与查看攻击链发现
- 把 agent 能力作为 SDK 集成到自定义编排器
- 在编码 agent 中通过 MCP 调用渗透测试工具流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L197: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L223: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5150 --> 23321
    line [6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807]
```

2026-11-23 6,664 → 2026-12-22 21,807（+15,143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1377ae31f2dc` · [字段定义](../../DATASET.md)*
