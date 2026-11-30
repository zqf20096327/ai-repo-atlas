# aayushch/laya

⭐ 840 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/aayushch/laya) · [官网](https://laya.aay.sh) · 个人维护

**本地 LLM 驱动的通知聚合中心：汇集多平台通知并生成可审批行动卡**

本地优先的桌面应用（Tauri + Python FastAPI），聚合 Gmail、Slack、GitHub、Jira、Notion、Outlook、日历等工具的事件，经 LLM 驱动的多角色 agent 做分类、研究与行动暂存，输出待审批的 Action Card。LLM 通过 Ollama/LM Studio 本地运行，或以自带 API key 接入云模型；检索采用 ChromaDB 向量与 SQLite FTS5 的混合排序。提供 macOS/Windows/Linux 预编译安装包，运行无需自装 Python/Node/Rust，从源码开发则需三套工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件按 Engineer/Comms/Ops 等 6 类角色路由，附 AI 优先级排序
- 混合检索：ChromaDB 向量 + BM25，经 Reciprocal Rank Fusion 合并
- Corpus 本地文档解析入库，聊天回答带页级引用并可经 MCP 访问
- 预算追踪按功能拆分 LLM 成本，达月度上限自动暂停

## 适用场景

- 把 Slack/邮件/工单通知汇到一个界面并预先拟好回复
- 本地模型处理工作通知以满足隐私要求
- 跨平台追踪同一个人、工单或 PR 的关联线索

## 场景标签

`AI 助手` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L8: Laya is an open-source, local-first AI notification command center that aggregates Slack, Gmail, GitHub, Jira, Notio
> L51: - **Multi-persona brain:** Routes events to specialized AI personas (Engineer, Comms, Ops, Sales, HR, Finance) with
> L83: |LLM Interface|LiteLLM (supports Anthropic, OpenAI, Google, Ollama)|

## 星数曲线

```mermaid
xychart-beta
    title "aayushch/laya 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 748 --> 848
    line [770, 772, 778, 780, 782, 784, 756, 806, 814, 813, 817, 819, 821, 823, 825, 828, 830, 833, 834, 835, 836, 839, 840, 840]
```

2026-10-28 770 → 2026-11-30 840（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `f2da98ed9d46` · [字段定义](../../DATASET.md)*
