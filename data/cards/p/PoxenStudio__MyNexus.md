# PoxenStudio/MyNexus

⭐ 23 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/PoxenStudio/MyNexus) · [官网](https://mybooks.top) · 组织维护 · 中文 README

**自托管电子书知识库：将 EPUB/PDF/TXT 转为可问答 RAG**

私有化部署的书籍知识库系统：导入 EPUB、文本型 PDF、TXT 后自动完成解析、清洗、分块、向量化，构建可检索可问答的 RAG 知识库，并提供书籍总结、章节总结、会话问答、思维导图输出与管理后台（任务监控、Token 管理）。由 Go core-api、Python FastAPI worker、Vue3 前端三个服务组成，默认 SQLite 与 ChromaDB，数据落在本地挂载目录。扫描版 PDF 不支持（需 OCR），无 LLM Key 时问答与总结不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 EPUB/文本型 PDF/TXT 导入并自动分块向量化
- 提供书籍总结、章节总结、问答与思维导图输出
- Embedding 默认本地模型，LLM 支持 OpenAI 兼容接口与 Ollama
- 默认 SQLite + ChromaDB，Docker 单容器部署，数据持久化在挂载卷

## 适用场景

- 在 NAS 上自建私人电子书问答知识库
- 对已读书籍生成章节与全书总结、思维导图
- 通过管理后台跟踪书籍解析任务与 API Token

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: 一个私有化的书籍知识库化系统，目标是将您的电子书内容转化为可检索、可问答、可扩展的知识资产。
> L50: MyNexus 将 EPUB / 文本型 PDF / TXT 电子书导入后，自动完成解析、清洗、分块、向量化，构建可检索、可问答（RAG）的书籍知识库，并配套一个管理后台用于查看书籍、任务处理状态与 API Token 管理，服务
> L55: - **worker**（Python + FastAPI）：无状态的能力节点层，负责解析 / 清洗 / 分块 / 向量化 / 检索 / LLM 问答，通过 HTTP 回调向 core-api 汇报任务进度与结果。向量存储默认使用

## 星数曲线

```mermaid
xychart-beta
    title "PoxenStudio/MyNexus 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9 --> 24
    line [10, 18, 22, 23]
```

2026-12-16 10 → 2026-12-20 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `472fc8d8c912` · [字段定义](../../DATASET.md)*
