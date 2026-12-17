# yashrajagawane/SentinelRAG

⭐ 10 · Python · NOASSERTION · 推送 2026-08-31 · [GitHub](https://github.com/yashrajagawane/SentinelRAG) · 个人维护

**上传 PDF 即可自然语言问答的 Agentic RAG 知识助手**

全栈 RAG 应用：用户通过 Next.js 界面上传 PDF，后端完成文本提取、分块、Sentence Transformers 嵌入并持久化到 ChromaDB；问答时执行相似度检索并将命中片段与问题组装为提示词交给 Gemini 生成带来源引用的回答。支持多模型（Gemini/Gemma/Qwen/Llama）与自动选择，可选配置 Groq、OpenRouter API key。提供 FastAPI 后端与 REST API、Swagger 文档、Docker Compose 部署与 Render 部署说明，MIT 许可，作者为学生开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 上传→分块→嵌入→ChromaDB 检索→LLM 回答的完整流水线
- 多 LLM 支持（Gemini 2.5 Flash、Gemma、Qwen、Llama 3.3）与自动模型选择
- 回答附带来源页码引用与元数据保留
- 提供 Docker Compose 部署、健康检查与 Swagger/ReDoc API 文档

## 适用场景

- 上传学术论文或教材 PDF，就内容提问并核对来源
- 自托管一套带引用的私有文档问答系统
- 作为 RAG 架构的参考实现部署到 Render 等平台

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L22: SentinelRAG is a modern **Retrieval-Augmented Generation (RAG)** platform that lets users upload PDF documents and 
> L49: |🤖 **Multi-LLM Support**|Gemini 2.5 Flash, Gemma, Qwen, Llama 3.3, with automatic model selection|
> L80: |9. LLM Response|Gemini generates an answer using the retrieved context|

## 星数曲线

```mermaid
xychart-beta
    title "yashrajagawane/SentinelRAG 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e9575ec6c07a` · [字段定义](../../DATASET.md)*
