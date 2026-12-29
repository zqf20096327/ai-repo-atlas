# alokemajumder/Wazuh-MCP-Server

⭐ 311 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**给安全运营团队：把 LLM 客户端接入 Wazuh SIEM 查询与响应**

面向 Wazuh SIEM 的 Model Context Protocol 服务器，提供 61 个工具分属 8 个工具集，覆盖告警查询与分诊、实体时间线、ATT&CK 攻击链排序、漏洞优先级（CISA KEV/FIRST EPSS）、合规检查（PCI-DSS、HIPAA、GDPR、NIST、ISO 27001）与 14 个需 wazuh:write 作用域的主动响应及回滚工具。以 Streamable HTTP 传输，支持 API key 换发 bearer token、OAuth 2.0/PKCE 与 OIDC 登录，默认只读。经 Docker Compose 或 GHCR 多架构镜像部署，支持多集群路由与本地 LLM 栈（vLLM + Open WebUI）。服务器自身不调用模型，仅执行工具。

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

- 61 个 MCP 工具，含告警分诊、威胁狩猎、漏洞排序与主动响应及回滚验证
- 默认只读，写工具需 wazuh:write 作用域且不隐式授予
- OAuth 2.0/PKCE、OIDC（Entra ID/Okta/Keycloak）与 API key 认证，带审计日志
- compose.local-llm.yml 提供 vLLM + Open WebUI 本地模型栈，数据默认不出网

## 适用场景

- 把 Claude 或 Open WebUI 接入 SOC 做告警分诊与事件响应
- 按利用证据（KEV/EPSS）而非仅 CVSS 给开放 CVE 排序
- 运行 PCI-DSS/HIPAA/ISO 27001 合规检查与差距分析
- 气隙或内网环境中搭配本地模型操作 SIEM 数据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server for the Wazuh SIEM.**
> L5: Let your Agents or an MCP client — Claude, Open WebUI backed by a local model, or any client that speaks Streamable 
> L125: The server does not call a model; it only executes tools. To keep SIEM data on-premises, pair it with a local mode

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-MCP-Server 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 304 --> 312
    line [305, 306, 308, 310, 311, 311]
```

2026-12-20 305 → 2026-12-29 311（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6430389d82bc` · [字段定义](../../DATASET.md)*
