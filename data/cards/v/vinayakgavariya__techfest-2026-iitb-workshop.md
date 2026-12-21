# vinayakgavariya/techfest-2026-iitb-workshop

⭐ 16 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vinayakgavariya/techfest-2026-iitb-workshop) · 个人维护

**面向初学者的 RAG/MCP/AI agent 纯 Python 工作坊**

TechFest 2026（IIT Bombay）的动手教学工作坊仓库，分三个递进部分：从零实现 RAG（分块、TF-IDF 嵌入、余弦相似度、向量存储、原始 HTTP 调用 LLM，可选 PDF 支持）、实现 MCP 服务器与客户端（基于 stdio 的 JSON-RPC，可接入 Claude/Cursor/VS Code）、实现带工具调用的 agent。全程仅用 Python 标准库，无框架、无 pip 安装，采用带 # TODO 的 starter 文件加分步指南，并提供隐藏答案与 checkpoints 目录供追赶进度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖：仅用 Python 标准库实现 RAG、MCP 与 agent
- MCP 服务器使用原始 JSON-RPC over stdio 实现
- 每步提供隐藏答案与 checkpoints 目录
- 提供 PDF 版讲义与离线模式

## 适用场景

- 参加 IIT Bombay TechFest 工作坊动手练习
- 自学理解 LangChain、向量库、MCP SDK 等框架底层原理
- 搭建可接入 Claude Desktop / Cursor / VS Code 的 MCP server

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L7: No frameworks, no `pip install`, no magic. Just Python's standard library and
> L16: |**1**|🔎 **RAG from Scratch**|A chatbot that answers questions about private documents: chunking, TF-IDF embeddings

## 星数曲线

```mermaid
xychart-beta
    title "vinayakgavariya/techfest-2026-iitb-workshop 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 13 --> 17
    line [14, 16, 16]
```

2026-12-17 14 → 2026-12-21 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `65c607658c59` · [字段定义](../../DATASET.md)*
