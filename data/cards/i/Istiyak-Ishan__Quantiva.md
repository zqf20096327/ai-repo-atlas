# Istiyak-Ishan/Quantiva

⭐ 3 · Python · 推送 2026-12-08 · [GitHub](https://github.com/Istiyak-Ishan/Quantiva) · [官网](https://github.com/Istiyak-Ishan/Quantiva/releases/latest) · 个人维护

**本地优先的桌面 Agentic RAG 与文档问答平台**

以 Tauri 2 + Next.js + FastAPI 构建的本地优先文档智能工作台：提供混合检索（稠密向量 + SQLite FTS5 BM25 经 RRF 融合）、页级内联引用与证据抽屉、经 AST 校验与 OS 内存上限约束的 Python Data Analyst 沙箱，并通过 MCP server 向 Claude Desktop 暴露该沙箱。可用嵌入式 SQLite/Qdrant 零容器运行，或以 Docker Compose 启动 Web 演示栈；内置 RAGAS v2 评测脚本。面向需要在本地处理 PDF/DOCX/XLSX/CSV 并要求可审计引用的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：稠密向量 + FTS5 BM25 经 RRF 融合，本地 cross-encoder 重排
- 多层加固 Python 沙箱：2-pass AST 校验、隔离子进程、OS 级 512 MiB 内存上限
- MCP server 以 stdio 或回环 SSE 暴露沙箱化 Python 执行
- 内置 RAGAS v2 评测与离线检索消融脚本，可复现基准

## 适用场景

- 在本地桌面环境对多格式企业文档做带引用的问答
- 让 Data Analyst agent 在沙箱中对表格数据执行生成的 Python
- 将本地沙箱化 Python 执行接入 Claude Desktop
- 复现 RAG 检索与生成的量化评测

## 场景标签

`文档问答` `RAG` `模型评测` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Local-First Agentic RAG & Document Intelligence Desktop Platform
> L14: *Private, auditable document intelligence that replaces a 5-container cloud RAG stack with a single local-first wor
> L14: *Private, auditable document intelligence that replaces a 5-container cloud RAG stack with a single local-first wor

## 星数曲线

```mermaid
xychart-beta
    title "Istiyak-Ishan/Quantiva 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a841ef742aa3` · [字段定义](../../DATASET.md)*
