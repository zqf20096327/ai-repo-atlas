# BitterSecurity/Decepticon

⭐ 22,548 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队人员的自主渗透测试 AI Agent**

Decepticon 是一个自主红队 Agent，按杀伤链阶段执行侦察、利用、提权、横向移动、C2 等攻击链。每次 Red 交互需操作员批准目标与 RoE，可选 Plan 模式生成规划文档。架构上分常驻管理面（LiteLLM、PostgreSQL、Neo4j、LangGraph）与按需拉起的沙箱面，所有命令在 Kali Linux 沙箱的持久 tmux 会话中运行，双网络隔离管理面与作战面。内置 16 个按杀伤链组织的专业 Agent，通过 Docker Compose 启动，也可作为 pip 客户端 SDK 接入自建运行时。README 附 XBOW 基准 102/104 通过的自报数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个按杀伤链阶段组织的专业 Agent，每个目标独立上下文窗口
- 命令在 Kali 沙箱持久 tmux 会话中运行，支持交互式工具自动续接
- 分层模型回退链：eco/max/test 三档 profile，支持订阅 OAuth 接入
- 提供终端 CLI、MCP server（供 Claude Code/Codex 调用）与 pip SDK 三种使用方式

## 适用场景

- 对已获授权的目标执行自动化红队攻击链演练
- 把渗透能力作为 MCP 工具挂到编码 Agent 中使用
- 在自家编排器中以 SDK 形式复用其 Agent 工厂与工具集

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L204: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L246: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N
> L88: **Prerequisites**: Docker and Docker Compose v2.

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5076 --> 24136
    line [6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548]
```

2026-11-24 6,664 → 2026-12-23 22,548（+15,884）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `acb833f5c7fc` · [字段定义](../../DATASET.md)*
