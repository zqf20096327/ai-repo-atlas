# saaslabsco/justcall-mcp-server

⭐ 26 · HTML · MIT · 推送 2027-01-01 · [GitHub](https://github.com/saaslabsco/justcall-mcp-server) · [官网](https://justcall.io) · 组织维护

**让 LLM 与 AI agent 通过 JustCall API 拨打电话和发短信的 MCP 服务器**

JustCall 官方的 MCP 服务器，通过远程端点 https://mcp.justcall.host/mcp 向 LLM 与 AI agent 暴露 66 个工具，覆盖通话管理、SMS/WhatsApp 消息、CRM 联系人、分析、Webhook、电话号码、预约、AI 通话分析与语音代理外呼等类别。提供 OAuth2 授权码流（PKCE/S256）与 Bearer token 认证，支持 Streamable HTTP 与 SSE 传输。使用方式为在 Claude Desktop、Claude Web 或 ChatGPT 的连接器中添加远程 URL 并填入 JustCall API key/secret；API 请求受 JustCall API key 的速率限制约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 66 个工具，覆盖通话、SMS、WhatsApp、联系人、分析、预约等类别
- OAuth2 授权码流（PKCE、S256）与 Bearer token 认证
- 远程 MCP 端点，支持 Streamable HTTP 与 SSE 传输
- 包含 AI 语音代理外呼与通话 AI 分析（转录/摘要/洞察）读取工具

## 适用场景

- 让对话式 AI 系统代表用户拨打和管理真实电话
- 让 AI agent 在对话中发送和回复 SMS/WhatsApp 消息
- 通过 LLM 查询通话 AI 分析与销售拨号器数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: The JustCall Model Context Protocol (MCP) Server lets Large Language Models (LLMs) and AI agents make real-world voi
> L9: - ⚙️ Seamless integration: Use the MCP standard to connect JustCall’s telephony capabilities with any LLM runtime or
> L103: The JustCall MCP Server provides 66 tools organized into the following categories:

## 星数曲线

```mermaid
xychart-beta
    title "saaslabsco/justcall-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d57f9f79212f` · [字段定义](../../DATASET.md)*
