# PoxenStudio/MyNexus

⭐ 24 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/PoxenStudio/MyNexus) · [官网](https://mybooks.top) · 组织维护 · 中文 README

**私有部署的电子书 RAG 知识库：检索、问答、摘要与思维导图**

私有部署的书籍知识库系统：导入 EPUB、文本型 PDF、TXT 后自动执行解析、清洗、分块、向量化，并生成章节摘要、全书摘要与中英文关键词，形成可检索、可问答的书库。问答基于向量 RAG，回答附引用编号与原文片段，支持流式输出与思维导图生成；管理后台提供仪表盘、任务监控、API Token 与审计日志。系统由 Go core-api、Python worker、Vue web-ui 组成，打包为单个 Docker 镜像，部署到 NAS 或服务器；扫描版 PDF 不支持。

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

- 书籍导入后自动完成解析→清洗→分块→向量化流水线，并生成章节/全书摘要与关键词
- RAG 问答带引用编号、章节标题与命中原文片段，支持流式输出与思维导图
- Embedding 与 LLM 支持本地模型、OpenAI 兼容接口和 Ollama，可在设置页或环境变量切换
- SQLite 默认单文件存储，可切换 Postgres；Docker 单镜像含 core-api、worker、web-ui 三个进程

## 适用场景

- 把个人电子书库变成可提问检索的知识库
- 在 NAS 或服务器上私有化部署书籍问答服务
- 配合 MyBooks 书库与 MyReader 阅读器使用

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: MyNexus 是一个私有部署的书籍知识库系统。把 EPUB、文本型 PDF 或 TXT 电子书上传进来，系统会自动完成解析、清洗、分块和向量化，并生成章节摘要、全书摘要与关键词，形成一套能检索、能追问的书库。
> L19: - **检索问答**：基于向量的 RAG 问答，命中结果按章节聚合再取原文，回答带引用编号、章节标题和原文片段，支持流式输出。
> L78: - **worker**（Python + FastAPI）：无状态的能力节点层，负责解析 / 清洗 / 分块 / 向量化 / 检索 / LLM 问答，通过 HTTP 回调向 core-api 汇报任务进度与结果。向量存储默认使用

## 星数曲线

```mermaid
xychart-beta
    title "PoxenStudio/MyNexus 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 25
    line [10, 18, 22, 23, 24]
```

2026-12-16 10 → 2026-12-21 24（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `55997e8bc5b9` · [字段定义](../../DATASET.md)*
