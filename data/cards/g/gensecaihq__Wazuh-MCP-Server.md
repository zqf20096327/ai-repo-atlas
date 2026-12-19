# gensecaihq/Wazuh-MCP-Server

⭐ 304 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gensecaihq/Wazuh-MCP-Server) · [官网](https://wazuhmcp.netlify.app/) · 组织维护

**让 LLM 客户端查询 Wazuh SIEM 并执行安全响应的 MCP 服务器**

面向 Wazuh SIEM 的 Model Context Protocol 服务器，提供 56 个工具（42 读 / 14 写），覆盖告警分诊、威胁分析、漏洞管理、合规检查（PCI-DSS、HIPAA、SOX、GDPR、NIST、ISO 27001）与主动响应（隔离、阻断、回滚及验证）。默认只读，写工具需 wazuh:write scope；支持 bearer token、OAuth 2.0 with PKCE 及 OpenID Connect 登录，带审计日志与多集群路由。通过 Docker Compose 或 GHCR 多架构镜像部署，要求 Wazuh 4.8.0–5.0.0；服务器本身不调用模型，需搭配 MCP 客户端使用。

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

- 56 个工具分 8 个 toolset，覆盖告警、漏洞、合规与主动响应
- scope 型 RBAC：写工具需显式 wazuh:write scope，默认只读
- OAuth 2.0 (PKCE)、OpenID Connect (Entra ID/Okta/Keycloak 等) 与 API key 三种认证
- 提供 vLLM + Open WebUI 本地模型栈（compose.local-llm.yml）保持数据本地化

## 适用场景

- 让 Claude 或其他 MCP 客户端查询 Wazuh 告警与漏洞数据
- 通过对话式客户端执行主机隔离等主动响应并验证结果
- 生成 PCI-DSS / ISO 27001 合规检查与差距分析报告
- 用本地模型接入 SOC 数据，避免数据外发

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server for the Wazuh SIEM.**
> L120: The server does not call a model; it only executes tools. To keep SIEM data on-premises, pair it with a local mode

## 星数曲线

```mermaid
xychart-beta
    title "gensecaihq/Wazuh-MCP-Server 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 274 --> 306
    line [276, 277, 278, 279, 281, 282, 283, 286, 287, 288, 289, 288, 290, 291, 295, 296, 297, 299, 301, 304, 304]
```

2026-11-20 276 → 2026-12-19 304（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `26464dc71c24` · [字段定义](../../DATASET.md)*
