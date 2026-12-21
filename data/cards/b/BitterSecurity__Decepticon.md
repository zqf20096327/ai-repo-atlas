# BitterSecurity/Decepticon

⭐ 20,968 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**面向红队的自主渗透测试 AI Agent**

Decepticon 是一个开源的自主红队 Agent，按杀伤链阶段组织 16 个专项 Agent，执行侦察、漏洞利用、提权、横向移动、C2 等攻击链；命令在 Kali Linux 沙箱（sandbox-net 独立网络）内的持久 tmux 会话中运行，Neo4j 保存发现结果。通过 Docker Compose 启动本地核心服务（LiteLLM、PostgreSQL、LangGraph 等），支持 MCP 接入 Claude Code/Codex，另提供 PyPI 客户端 SDK。使用需目标授权（RoE）。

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

- 16 个按杀伤链阶段组织的专项 Agent，每个目标独立上下文窗口
- 命令在 Kali 沙箱持久 tmux 会话中运行，支持交互式工具自动跟进
- 基于凭据的分层模型回退链，经 LiteLLM 路由多个提供商
- 提供终端 CLI、MCP 服务器与 pip 客户端 SDK 三种使用方式

## 适用场景

- 在授权红队演练中执行 OPPLAN 攻击链
- 将 Decepticon 作为 MCP 工具接入 Claude Code/Codex 编码代理
- 基于 SDK 构建自定义编排或研究集成
- 以攻击→防御→验证闭环改进防御（规划中的 Offensive Vaccine）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L184: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L196: **Hardened sandbox isolation.** All commands run inside a Kali Linux sandbox on a dedicated operational network (`
> L226: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5233 --> 22398
    line [6663, 6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968]
```

2026-11-22 6,663 → 2026-12-21 20,968（+14,305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5ea1ed2baf70` · [字段定义](../../DATASET.md)*
