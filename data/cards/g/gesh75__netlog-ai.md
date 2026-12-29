# gesh75/netlog-ai

⭐ 18 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gesh75/netlog-ai) · [官网](https://gesh75.github.io/netlog-ai/) · 个人维护

**网络运维本地 AI 平台：多厂商 syslog 分析、根因关联与带引用的修复手册**

面向网络运维场景的本地可运行分析平台：接收多厂商设备（Cisco、Juniper、Arista、Fortinet、Palo Alto、FRR 等）的 syslog（UDP/TCP/TLS，RFC 6587），写入 SQLite WAL spool，经清洗与拓扑感知抑制后跨厂商关联为根因事件，并基于 BM25 检索生成带 `[S#]` 引用的修复手册。LLM 调用统一走 `llm.query()` 网关：先做可逆令牌脱敏，默认禁止云端回退（`ALLOW_CLOUD_FALLBACK=false`），本地路径无需 API key。含 RBAC（viewer/operator/admin）、哈希链审计日志、Jira/ServiceNow/webhook 工单分流、Ansible/Nornir 自动化导出、21 个 MCP 工具，及 Docker 部署与 Hugging Face 浏览器试用版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多厂商 syslog 解析与跨厂商根因关联（如 FortiGate SLA→IPsec→Junos BGP 链）
- LLM 网关先脱敏后调用，默认无云端回退，本地路径无需 API key
- 带 `[S#]` 证据引用的修复手册，输出可执行 CLI/Ansible/Nornir 且经 SafetyGuardrail 审查
- RBAC 三级角色、追加式哈希链审计日志、21 个 MCP 工具

## 适用场景

- 数据中心多厂商网络的日志分类与根因事件聚合
- 合规要求日志不出主机时的本地 LLM 运维分析
- 对接 Jira/ServiceNow 自动开票并附带修复步骤与回滚块
- 通过 Kibana/Splunk/Loki/LibreNMS 连接器拉取既有日志源做分析

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L15: > **Network logs in. Ranked actions out.** A local, dark-themed dashboard that classifies syslog from data-center, 
> L68: - Pluggable LLM backend — **local Docker Model Runner** (Qwen, Llama), **Anthropic Claude**, or **xAI Grok**. No te
> L95:  - **Single gateway:** every LLM call goes through `llm.query()`, which sanitizes first, then applies per-incident 

## 星数曲线

```mermaid
xychart-beta
    title "gesh75/netlog-ai 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-24", "2026-12-29"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c23cd6729858` · [字段定义](../../DATASET.md)*
