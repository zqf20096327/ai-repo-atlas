# gensecaihq/Wazuh-MCP-Server

⭐ 288 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gensecaihq/Wazuh-MCP-Server) · [官网](https://wazuhmcp.netlify.app/) · 组织维护

**把 Wazuh SIEM 接入 MCP 客户端的安全工具服务器**

面向 Wazuh SIEM 的 MCP 服务器：向 Claude、Open WebUI 等支持 Streamable HTTP 的 MCP 客户端提供 55 个安全工具，覆盖告警分诊、威胁狩猎、漏洞管理、合规检查（PCI-DSS/HIPAA/GDPR/NIST/ISO 27001）与主动响应（隔离、阻断、回滚、验证）。默认只读，写工具需显式 wazuh:write 作用域；支持 API key 换 bearer token、OAuth 2.0 + PKCE 及 OIDC 登录，带 RBAC 与审计日志。要求 Wazuh 4.8.0–4.14.11，5.x 不支持；Docker Compose 或 GHCR 多架构镜像部署。服务器本身不调用模型，本地模型需另配 vLLM + Open WebUI 栈。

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

- 55 个工具分 8 个工具集：41 读 + 14 写，写工具需显式授权作用域
- OAuth 2.0（授权码 + PKCE）、bearer token 与 OIDC 提供商（Entra ID、Okta、Keycloak 等）认证
- 主动响应含隔离/阻断/回滚/验证四类工具，配审计日志
- 本地化部署路径：vLLM + Open WebUI 组合栈与面向小模型的工具集过滤

## 适用场景

- 在 Claude Desktop 或 Open WebUI 中查询和分诊 Wazuh 告警与漏洞
- 用对话式客户端执行主机隔离等主动响应操作并验证结果
- 以本地模型对接 SOC 数据，避免 SIEM 数据出内网
- 对 Wazuh 数据跑 PCI-DSS、ISO 27001 等合规检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server for the Wazuh SIEM.**
> L5: Lets an MCP client — Claude, Open WebUI backed by a local model, or any client that speaks Streamable HTTP — query a

## 星数曲线

```mermaid
xychart-beta
    title "gensecaihq/Wazuh-MCP-Server 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 254 --> 292
    line [257, 267, 268, 269, 270, 271, 272, 273, 275, 276, 277, 278, 279, 281, 282, 283, 286, 287, 288, 289, 288, 288]
```

2026-11-07 257 → 2026-12-07 288（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `91d625061034` · [字段定义](../../DATASET.md)*
