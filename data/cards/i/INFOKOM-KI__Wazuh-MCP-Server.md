# INFOKOM-KI/Wazuh-MCP-Server

⭐ 134 · Python · BSD-3-Clause · 推送 2026-12-13 · [GitHub](https://github.com/INFOKOM-KI/Wazuh-MCP-Server) · 组织维护 · 中文 README

**面向蓝队/安全运营的 Wazuh SIEM MCP 服务器**

面向 Claude Desktop 或任意 MCP 客户端的防御性 MCP 服务器，接入 Wazuh SIEM（OpenSearch 索引器与 Manager API），提供 174 个工具与 4 个资源，覆盖威胁情报查询、MITRE ATT&CK 关联、攻击图、LangGraph 调查工作流、本地案例 RAG、主机取证等。所有工具调用经审计、脱敏、截断管线；传输支持 stdio 与带 API key 鉴权的 streamable_http。依赖外部 Wazuh 实例与各威胁情报 API key（均可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 174 个工具 + 4 个资源，支持 WAZUH_READ_ONLY 只读模式与默认 wazuh:read 范围的入站 API key
- 统一管线：审计日志 → 调用 → 脱敏 → 截断，出站 HTTP 带熔断器
- 接入 9+ 威胁情报提供方（AbuseIPDB、VirusTotal、MISP 等，均可选）
- 本地案例 RAG（SQLite 检索语料）与调查记忆为可选功能

## 适用场景

- 让 MCP 客户端通过对话查询和分析 Wazuh 告警与事件
- 蓝队对 IOC 做多源威胁情报富化与 ATT&CK 关联
- 在只读模式下为分析师提供安全的 SIEM 查询入口

## 场景标签

`网络安全` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: A defensive MCP server for Claude Desktop / any MCP client, the blue-team counterpart to
> L11: intelligence, MITRE-driven 3-Sum APT correlation, attack graphing, LangGraph investigation
> L22:                  ├─ wazuh/         Indexer (OpenSearch) + Manager API (JWT auth)

## 星数曲线

```mermaid
xychart-beta
    title "INFOKOM-KI/Wazuh-MCP-Server 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 107 --> 135
    line [109, 110, 113, 112, 113, 116, 117, 118, 126, 127, 128, 130, 133, 133]
```

2026-12-04 109 → 2027-01-02 133（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cacc6c93ae19` · [字段定义](../../DATASET.md)*
