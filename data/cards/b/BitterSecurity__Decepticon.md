# BitterSecurity/Decepticon

⭐ 24,298 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队/安全团队的自主渗透测试 AI Agent**

Decepticon 是一个自主红队 Agent：读取经操作员批准的目标与 RoE（交战规则），按杀伤链阶段组织 16 个专业 agent 执行侦察、利用、提权、横向移动、C2 等攻击链。所有命令在专用 Kali Linux 沙箱（sandbox-net）内持久 tmux 会话中运行，与管理平面隔离；默认启动栈包含 LiteLLM、PostgreSQL、Neo4j、LangGraph 等服务，BloodHound CE、Sliver C2 等按需启动。以 CLI+Docker Compose 形式分发，另提供 pip SDK 与 MCP server 接入 Claude Code/Codex；桌面与移动端未发布，Rust 运行时为源码预览。README 报告 XBOW 基准 102/104 通过。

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

- 16 个按杀伤链阶段组织的专业 agent，每个目标使用独立上下文窗口
- 所有命令在 Kali Linux 沙箱的持久 tmux 会话中运行，支持交互式工具
- 两层网络隔离架构（管理平面 decepticon-net / 作战平面 sandbox-net）
- 分层模型回退链，支持订阅 OAuth 与本地 Ollama

## 适用场景

- 在授权范围内让 agent 执行红队交战与攻击链
- 把 Decepticon 作为 MCP 工具接入 Claude Code 或 Codex
- 用 SDK 构建自己的编排器或安全产品
- 在 CI/开发环境用 test 档低配模型做渗透流程验证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L250: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L276: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi
> L292: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5153 --> 26038
    line [6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560, 23903, 24298]
```

2026-11-28 6,893 → 2026-12-27 24,298（+17,405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cd6653ea3a8e` · [字段定义](../../DATASET.md)*
