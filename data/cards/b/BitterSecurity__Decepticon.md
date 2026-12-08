# BitterSecurity/Decepticon

⭐ 7,737 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队的自主渗透测试 Agent：执行完整攻击链**

开源 CLI/TUI 形态的自主红队 Agent：读取经操作者授权的目标与 RoE，按杀伤链阶段组织 16 个专项 Agent（侦察、利用、提权、横向移动、C2 等），在 Kali Linux 沙箱的 tmux 持久会话中执行交互式命令。运行依赖 Docker Compose 启动的本地服务栈（LiteLLM、PostgreSQL、Neo4j、LangGraph），专项负载（BloodHound CE、Sliver C2、REA/Ghidra）按需启动。提供 pip SDK、MCP server 接入 Claude Code/Codex，附带 XBOW 基准结果。项目正在向 Rust 移植并准备桌面版。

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
- Kali 沙箱双网络隔离，tmux 持久会话支持交互式工具
- 按凭证优先级构建的分层 provider 回退链，含 Ollama 本地模型
- 可作为 pip 客户端 SDK 或 MCP server 被其他 agent 调用

## 适用场景

- 在授权范围内执行自动化红队攻击链演练
- 为编码 agent 接入渗透测试 MCP 工具
- 以 Python SDK 构建自定义安全编排器
- 对蓝队防御能力做持续性验证

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L147: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L189: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N
> L121: `decepticon` is a **client SDK**: it ships the agent factories, middleware, tools, and skills, and routes LLM call

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6450 --> 7854
    line [6567, 6578, 6582, 6586, 6598, 6601, 6610, 6625, 6633, 6643, 6651, 6659, 6663, 6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 7737]
```

2026-11-08 6,567 → 2026-12-08 7,737（+1,170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fbe56b1aa826` · [字段定义](../../DATASET.md)*
