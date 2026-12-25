# BitterSecurity/Decepticon

⭐ 23,560 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队/安全团队的自主渗透测试 Agent（CLI）**

Decepticon 是开源自主红队 Agent，以终端 CLI 加 Docker Compose 栈交付。按杀伤链阶段组织 16 个专业 agent，在操作员授权的目标与 RoE 下执行侦察、利用、提权、横向移动、C2 等攻击链；所有命令在隔离的 Kali Linux 沙箱网络中以持久 tmux 会话运行。启动时拉起 LiteLLM、PostgreSQL、Neo4j、LangGraph 等核心服务，专业组件按需启动。支持 MCP server 接入编码 agent，并提供 PyPI 客户端 SDK（仍需运行时服务）。桌面应用尚未发布。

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

- 16 个按杀伤链阶段组织的专业 agent，每个目标独立上下文窗口
- 命令在 Kali 沙箱专用网络中以持久 tmux 会话运行
- 分层模型配置与多提供商 fallback 链（含本地 Ollama）
- 提供 MCP server 接入 Claude Code/Codex 与 PyPI SDK

## 适用场景

- 在授权范围内让 agent 自主执行红队攻击链
- 对 Web 目标运行自动化渗透测试工作流
- 把 agent 能力作为库集成到自研安全编排系统

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L245: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L271: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi
> L287: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5043 --> 25243
    line [6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560]
```

2026-11-26 6,726 → 2026-12-25 23,560（+16,834）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e041ad728e9` · [字段定义](../../DATASET.md)*
