# ainoolau/Vezo

⭐ 4 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ainoolau/Vezo) · [官网](https://vezo-iota.vercel.app/) · 个人维护

**面向大学生的 RAG 多模态日程助手与时间管理工具**

面向多任务并行（学业+工作/通勤）大学生的日程管理智能助手：本地多模态提取（PyMuPDF 表格检测、RapidOCR、Whisper tiny）处理培养方案 PDF、截图与音频，Qdrant 两阶段检索（Bi-Encoder + Cross-Encoder 重排）并附可点击的原文引用，LLM 调用前有领域外问题拦截；日期与作息规则全部由纯 Python 确定性引擎处理，睡眠时段修改返回 HTTP 409 且强制人工确认。后端 FastAPI + SQLite + Azure Blob 快照同步，前端 Next.js PWA，支持 QR Code 免账号多端配对与 .ics 导出，Docker Compose 一键启动 Qdrant/MLflow/API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 RAG：Qdrant Bi-Encoder 检索 + Cross-Encoder mmarco-mMiniLMv2 重排，Golden Set Hit@1 90.9%
- 确定性日程引擎：周循环、睡眠窗口保护、冲突审计在纯 Python 中实现，写入需确认
- 多模态摄取：PDF 表格、RapidOCR ONNX 识别、Whisper tiny 语音转录，本地 PII 清洗（LGPD）
- 可安装 PWA + QR Code 免账号配对 + RFC 5545 .ics 日历导出

## 适用场景

- 把分散在培养方案 PDF、截图和语音消息里的课程安排导入统一日程
- 在保留睡眠时段的前提下自动生成和重排学习计划块
- 基于个人上传文档的私人问答，回答附带原文引用
- 手机与电脑之间免注册同步日程数据

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L6:  Assistente inteligente para universitários em multijornada, combinando RAG Multimodal em 2 etapas, Sistema Multiage
> L26: - **Respostas fundamentadas em evidências reais:** extração multimodal local (`PyMuPDF` com detecção de tabelas, `R
> L67: |**RAG & Extração Multimodal**|Qdrant (`v1.12.1` / Qdrant Cloud), `sentence-transformers/paraphrase-multilingual-Mi


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3ac663c571d5` · [字段定义](../../DATASET.md)*
