# weiwill88/Local_Pdf_Chat_RAG

⭐ 964 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/weiwill88/Local_Pdf_Chat_RAG) · [官网](https://github.com/weiwill88/Local_Pdf_Chat_RAG#readme) · 个人维护 · 中文 README

**面向开发者的可检视本地 PDF 问答 RAG 参考实现**

以教学与参考为目的的 Python RAG 完整实现：文档解析、分块、嵌入、FAISS 稠密检索、BM25 关键词检索、混合合并与可选重排（cross_encoder 或 llm）按请求处理顺序拆分为可替换模块，答案生成支持本地 Ollama、SiliconFlow 及 OpenAI 兼容 API 三类后端。提供 Gradio Web UI 与 FastAPI REST 两种接口，默认仅绑定 127.0.0.1，局域网部署需配置令牌/口令等凭据。README 明确声明非生产就绪：索引存于进程内存需重启重建，PDF 仅读取文本层不含通用 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FAISS+BM25 混合检索与可选 CrossEncoder/LLM 重排
- 本地 Ollama、SiliconFlow、OpenAI 兼容 API 多后端配置
- Gradio UI 与 FastAPI REST 双接口
- 支持 PDF/TXT/Markdown/DOCX/XLS(X)/PPTX 文档

## 适用场景

- 逐模块学习 RAG 流水线的完整实现细节
- 本地运行 PDF 文档问答实验
- 基于 FastAPI 端点搭建文档问答原型

## 场景标签

`RAG` `文档问答` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L13: Local PDF Chat RAG is an educational and reference implementation for developers who want to inspect the complete r
> L15: > This repository is intended for learning and experimentation. It is not a production-ready knowledge-base service
> L41: - **Multiple model backends**: local Ollama, SiliconFlow, and OpenAI-compatible APIs.

## 星数曲线

```mermaid
xychart-beta
    title "weiwill88/Local_Pdf_Chat_RAG 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 960 --> 966
    line [962, 963, 962, 961, 962, 963, 965, 964, 964]
```

2026-12-01 962 → 2026-12-31 964（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2d37c0b51826` · [字段定义](../../DATASET.md)*
