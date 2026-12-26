# alokemajumder/Wazuh-MCP-Server

⭐ 310 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**把 Wazuh SIEM 接入 MCP 客户端的服务器：61 个安全运营工具**

面向 Wazuh SIEM 的 MCP 服务器，通过 Streamable HTTP 端点向 Claude、Open WebUI 等 MCP 客户端提供 61 个工具（8 个工具集），覆盖告警检索、漏洞查询与优先级排序、实体时间线、ATT&CK 攻击链分析、合规检查（PCI-DSS/HIPAA/SOX/GDPR/NIST/ISO 27001）及带验证与回滚的主动响应。默认只读，写操作需显式授予 wazuh:write 作用域；支持 OAuth 2.0/PKCE、API key、多集群路由；README 说明本地模型经 vLLM + Open WebUI 组合使用，服务器自身不调用模型。支持 Wazuh 4.8.0–4.14.11 与 5.0.0。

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

- 61 个工具分 8 个工具集，含告警、漏洞、合规、主动响应
- 默认只读，14 个写操作需 wazuh:write 作用域
- 本地模型部署栈（vLLM + Open WebUI），数据不出内网
- OAuth 2.0 (PKCE) + API key 鉴权与多集群路由

## 适用场景

- 让 Claude 或本地 LLM 查询 Wazuh 告警与漏洞数据
- 通过对话执行主机隔离等主动响应并回滚验证
- 对 Wazuh 数据做 PCI-DSS/HIPAA/GDPR 等合规检查
- 气隙环境下用本地模型完成 SOC 告警分诊

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **A Model Context Protocol (MCP) server for the Wazuh SIEM.**
> L125: The server does not call a model; it only executes tools. To keep SIEM data on-premises, pair it with a local mode
> L5: Let your Agents or an MCP client — Claude, Open WebUI backed by a local model, or any client that speaks Streamable 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `60cdb2308986` · [字段定义](../../DATASET.md)*
