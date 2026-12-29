# Lummenna/Lummenna

⭐ 15 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Lummenna/Lummenna) · [官网](https://lummenna.com) · 个人维护

**为本地 LLM agent 提供本地优先的结构化记忆存储框架**

面向 LLM agent 的本地优先记忆库：以记忆宫殿结构（房间/轨迹/分块）组织记忆，检索融合 BM25（SQLite FTS5）、向量余弦相似与可选图遍历（RRF），并管理记忆生命周期（时间衰减/相似干扰/预算淘汰三层遗忘）。嵌入经 ONNX Runtime 本地运行，存储为单文件 SQLite，无云依赖。支持可恢复的 agent 会话（身份、转写窗口、检查点状态），提供 REST API、MCP 服务器（14 个工具）及 LangChain/LangGraph 适配器。单节点设计（单写 SQLite），社区版为 AGPL-3.0-or-later 预发布候选，另有商业 Pro 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索：BM25 + 向量 + 图遍历，RRF 融合
- 三层记忆遗忘机制与可恢复 agent 会话
- 本地 ONNX 嵌入 + 单文件 SQLite 存储，无云依赖
- MCP 服务器 14 个工具，支持 LangChain/LangGraph 适配

## 适用场景

- 给本地运行的 agent 加持久化、可检索的长期记忆
- 让重启后的 agent 会话从检查点恢复而非冷启动
- 对记忆内容做 PII 检测与加密存储的隐私场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: Lummenna is a **local-first memory store for LLM agents** — it organizes agent memories in a structured memory pala
> L29: - **Integrations.** LangGraph checkpoint saver, LangChain memory adapter, MCP server, FastAPI REST API.

## 星数曲线

```mermaid
xychart-beta
    title "Lummenna/Lummenna 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8 --> 16
    line [9, 13, 14, 15, 15]
```

2026-12-21 9 → 2026-12-29 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f588bfa46131` · [字段定义](../../DATASET.md)*
