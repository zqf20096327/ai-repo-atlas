# INFOKOM-KI/Wazuh-MCP-Server

⭐ 109 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/INFOKOM-KI/Wazuh-MCP-Server) · 个人维护

**为 MCP 客户端接入 Wazuh SIEM 的蓝队自动化服务器**

面向蓝队/安全运营的 MCP 服务器：通过 171 个工具与 4 个资源，让 Claude Desktop 等 MCP 客户端查询与操作 Wazuh SIEM（Indexer 经 OpenSearch、Manager API 经 JWT），覆盖多源威胁情报、MITRE ATT&CK 关联、攻击图、LangGraph 调查工作流、本地案例 RAG 与主机取证。内置审计日志、脱敏、截断、熔断器与只读作用域等机制；威胁情报 key 均可选，缺省时工具降级运行。通过 setup.sh 部署，支持 stdio 与 streamable_http 传输。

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

- 171 个工具 + 4 个资源，覆盖 Wazuh 查询、威胁情报、ATT&CK 关联与取证
- 统一管道：审计日志 → 调用 → 脱敏 → 截断（默认 100000 字符上限）
- 每上游独立的熔断器与配额/速率控制（AbuseIPDB/VirusTotal/RapidAPI 预算）
- 本地案例 RAG（SQLite 语料）与可选调查记忆存储

## 适用场景

- 在 Claude Desktop 中用自然语言查询 Wazuh 告警与代理配置
- 对 IoC 做多供应商威胁情报富化与配额管控
- 基于 MITRE ATT&CK 做事件关联与攻击图分析
- 以只读 API key 作用域接入 SOC 流程

## 场景标签

`网络安全` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: A defensive MCP server for Claude Desktop / any MCP client, the blue-team counterpart to
> L10: offensive tooling. **171 tools + 4 resources** (151 declare read-only; 143 register when `WAZUH_READ_ONLY=true`, of

## 星数曲线

```mermaid
xychart-beta
    title "INFOKOM-KI/Wazuh-MCP-Server 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30"]
    y-axis "stars" 92 --> 110
    line [93, 100, 102, 105, 106, 107, 108, 109, 109]
```

2026-10-28 93 → 2026-11-30 109（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `19cb32db93c7` · [字段定义](../../DATASET.md)*
