# alokemajumder/Wazuh-MCP-Server

⭐ 310 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**让 AI Agent 查询 Wazuh SIEM 并执行安全响应的 MCP 服务器**

面向 Wazuh SIEM 的 Model Context Protocol 服务器：通过 Streamable HTTP 端点向 Claude、Open WebUI 等 MCP 客户端提供 61 个工具（含威胁情报共 62 个），覆盖告警查询、漏洞优先级（CISA KEV/EPSS）、合规检查（PCI-DSS、HIPAA、GDPR 等）、实体时间线、MITRE ATT&CK 攻击链排序，以及 14 个带写权限的主动响应工具（隔离/回滚/验证）。默认只读，基于 scope 的访问控制，支持 API key、OAuth 2.0 + PKCE 与 OpenID Connect 登录。要求 Docker Compose v2、Wazuh 4.8.0–4.14.12 或 5.0.0；服务器本身不调用模型，需搭配客户端使用，本地模型可选用 vLLM + Open WebUI 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 61 个工具分 8 个工具集，另含 10 个引导式 SOC 工作流提示
- 默认只读；14 个写工具需显式 wazuh:write scope
- OAuth 2.0 + PKCE / API key / OpenID Connect（Entra ID、Okta、Keycloak 等）认证
- 提供 vLLM + Open WebUI 本地模型栈，数据不出内网

## 适用场景

- 让 Claude 或本地模型查询和分诊 Wazuh 告警
- 对话式执行主机隔离、IP 封禁等主动响应与回滚
- 生成 PCI-DSS/HIPAA/GDPR 等合规检查与差距分析
- 离线气隙环境下用本地模型做威胁狩猎

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server for the Wazuh SIEM.**
> L5: Let your Agents or an MCP client — Claude, Open WebUI backed by a local model, or any client that speaks Streamable 
> L125: The server does not call a model; it only executes tools. To keep SIEM data on-premises, pair it with a local mode

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-MCP-Server 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 304 --> 311
    line [305, 306, 308, 310, 310]
```

2026-12-20 305 → 2026-12-26 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bc067f55a87b` · [字段定义](../../DATASET.md)*
