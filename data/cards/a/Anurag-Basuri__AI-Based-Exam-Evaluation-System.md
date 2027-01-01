# Anurag-Basuri/AI-Based-Exam-Evaluation-System

⭐ 17 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Anurag-Basuri/AI-Based-Exam-Evaluation-System) · [官网](https://ai-based-exam-evaluation-system.vercel.app) · 个人维护

**教师用 AI 从课件出题并按 RAG 引据批改主观题的考试平台**

微服务架构的考试管理平台：Node/Express 网关加 Python/FastAPI agent-service。教师上传 PDF/DOCX/PPTX 等课件，经 LangGraph 对话式生成 MCQ 与主观题；学生交卷后经 BullMQ 队列走 Hybrid Dense+BM25 的 strict-RAG 流水线评分，返回分数、理由、引用文档与原文摘录，教师可复核改分。含教室邀请码、题库、考试生命周期、监考违规记录、争议处理与 CSV 导出。AI 依赖外部推理端点，全部不可达时退回 Node 侧启发式评分。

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

- LangGraph 状态机对话式生成试卷并经 SSE 流式呈现步骤
- 三层 strict-RAG 评分（strict_rag/reference_only/ungrounded）输出引用与原文摘录
- Groq/OpenRouter/Cerebras/HuggingFace 多端点熔断降级与故障回退
- ChromaDB 余弦检索加纯 Python BM25 重排，密集嵌入失败自动退回纯 BM25

## 适用场景

- 教师从上传的课件材料快速起草并迭代试题
- 主观题按课件内容或参考答案做有据评分与复核
- 组织带监考记录、自动保存与争议流程的在线考试

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L13:  A microservice-driven examination and automated assessment platform for educators and students. It pairs a LangGra
> L28: * **Conversational Exam Generation:** Upload classroom materials in **PDF, DOCX, DOC, PPTX, PPT, or TXT** format (u
> L29: * **Three-Tier Strict-RAG Evaluation:** Subjective answers are evaluated against retrieved study chunks (`strict_ra

## 星数曲线

```mermaid
xychart-beta
    title "Anurag-Basuri/AI-Based-Exam-Evaluation-System 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 16, 17, 17]
```

2026-12-02 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `aa475707a77a` · [字段定义](../../DATASET.md)*
