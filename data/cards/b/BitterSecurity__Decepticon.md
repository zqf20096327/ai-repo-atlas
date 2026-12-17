# BitterSecurity/Decepticon

⭐ 16,745 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**自主红队渗透测试 Agent：执行侦察到 C2 的完整攻击链**

面向授权红队场景的自主渗透测试 Agent，按杀伤链阶段组织 16 个专职 Agent，读取 OPPLAN 后执行侦察、漏洞利用、提权、横向移动、C2 等攻击链。所有命令在 Kali Linux 沙箱内持久 tmux 会话运行，管理面与沙箱面双网络隔离。基于 LangGraph 编排，经 LiteLLM 网关按分层回退链路由多家模型。提供 Docker Compose 安装脚本、pip SDK（客户端形式，需指向运行时服务）、以及可注册进 Claude Code/Codex 的 MCP server。附 XBOW 基准结果与致谢清单。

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

- 16 个按杀伤链阶段组织的专职 Agent，每个目标使用独立上下文窗口
- Kali Linux 沙箱内 tmux 持久会话执行交互式工具（msfconsole、sliver-client 等）
- 分层模型回退链，覆盖多家云与本地（Ollama）供应商及订阅 OAuth
- 提供 Docker 全栈安装、pip 客户端 SDK 与 MCP server 接入

## 适用场景

- 对获得书面授权的目标执行自主红队评估
- 把 Agent 作为 MCP 工具接入 Claude Code 或 Codex 编码代理
- 在自托管 web workspace 中观察 Agent 操作终端、浏览器、Ghidra 与 BloodHound
- 基于 SDK 构建自定义编排器或研究集成

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L163: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L189: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi
> L205: **Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia N

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5622 --> 17756
    line [6633, 6643, 6651, 6659, 6663, 6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745]
```

2026-11-18 6,633 → 2026-12-17 16,745（+10,112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `95147ad1f223` · [字段定义](../../DATASET.md)*
