# Sam-2610/medical-chatbot

⭐ 5 · Python · 推送 2026-11-21 · [GitHub](https://github.com/Sam-2610/medical-chatbot) · [官网](https://medical-chatbot2610.streamlit.app) · 个人维护

**基于 PDF 指南回答健康问题的 RAG 聊天机器人**

检索增强聊天机器人：ingest.py 读取 PDF 并按页切块、嵌入后上传 Pinecone；rag.py 检索 top-k 相似片段并让 LLM 仅依据这些片段作答，答案附 [1][2] 引用与来源面板（文件名、页码、相似度）；超出文档范围的问题直接拒答。支持任意 OpenAI 兼容 API（通过环境变量切换），带限流重试与多模型回退，eval.py 用 20 题测试集报告准确率与响应时间。提供 Streamlit 线上演示与云端部署步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅从索引的 PDF 指南作答，带页码级来源引用
- 超出范围的问题拒答而非猜测
- 兼容任意 OpenAI 兼容 API，改三个环境变量即可切换
- eval.py 20 题测试集与多轮评估结果记录

## 适用场景

- 为指定健康指南文档搭建带引用的问答机器人
- 学习 RAG 摄取-检索-生成流程的参考实现
- 在 Streamlit Community Cloud 上部署轻量问答应用

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: A retrieval-augmented chatbot that answers health questions **only from a set of PDF guides**, shows the source pass
> L13: 2. `rag.py` embeds the question, retrieves the top-k most similar chunks (cosine similarity), drops weak matches, a

## 星数曲线

```mermaid
xychart-beta
    title "Sam-2610/medical-chatbot 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-18 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8a953e54bfce` · [字段定义](../../DATASET.md)*
