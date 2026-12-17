# INFOKOM-KI/Wazuh-MCP-Server

⭐ 113 · Python · BSD-3-Clause · 推送 2026-12-13 · [GitHub](https://github.com/INFOKOM-KI/Wazuh-MCP-Server) · 组织维护 · 中文 README

**给蓝队/安全运营者的 Wazuh SIEM MCP 服务器：让 Claude 客户端执行 174 个安全工具**

面向蓝队（防御方）的 MCP 服务器，供 Claude Desktop 或任意 MCP 客户端接入，提供 174 个工具与 4 个资源，覆盖 Wazuh SIEM 查询、多供应商威胁情报富化、基于 MITRE ATT&CK 的 APT 关联、攻击图、LangGraph 调查工作流、本地案例 RAG 与主机取证。所有工具调用经过审计、脱敏、截断管线；默认入站 API key 为只读 wazuh:read 范围，支持 WAZUH_READ_ONLY 模式与 stdio/streamable_http 两种传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 174 个工具 + 4 个资源，统一经过审计→脱敏→截断调用管线
- 接入 Wazuh Indexer (OpenSearch) 与 Manager API (JWT 认证)
- 多供应商威胁情报集成（VirusTotal、AbuseIPDB、MISP、OTX 等，均为可选）
- 内置熔断器、速率限制、配额管理与响应上限等防护机制

## 适用场景

- 让 Claude Desktop 查询和分析 Wazuh 告警与事件数据
- 对 IOC 做多源威胁情报富化与 MITRE ATT&CK 关联分析
- 通过 LangGraph 工作流执行结构化的事件调查
- 以只读模式为安全运营团队提供受控的 SIEM AI 接入

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: A defensive MCP server for Claude Desktop / any MCP client, the blue-team counterpart to
> L10: offensive tooling. **174 tools + 4 resources** (154 declare read-only; 146 register when `WAZUH_READ_ONLY=true`, of

## 星数曲线

```mermaid
xychart-beta
    title "INFOKOM-KI/Wazuh-MCP-Server 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 105 --> 114
    line [106, 107, 108, 109, 110, 113, 112, 113]
```

2026-11-18 106 → 2026-12-17 113（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `943b56354361` · [字段定义](../../DATASET.md)*
