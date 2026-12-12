# olioDuan/CiteDeck

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/olioDuan/CiteDeck) · 个人维护

**本地 RAG 学习助手：PDF 课件问答并逐句标注幻灯片出处**

将本地文件夹中的 PDF 课件（讲义、技术演讲、培训材料）索引为逐张幻灯片的 FAISS 向量库，检索后仅依据检索内容作答，每句话附 (deck, slide) 格式引用；另从同一检索上下文生成带引用解析的 A–D 选择题自测。嵌入用 all-MiniLM-L6-v2，LLM 默认 deepseek-r1:8b 经 Ollama 本地运行，无需云端 API key，唯一网络访问是一次性模型下载。含检索前护栏（无关输入不调用 LLM）、Recall@K 评估与 PCA 嵌入可视化，通过 CLI 命令与 Gradio Web UI 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每句回答附幻灯片级引用（deck, slide 对）
- 全本地运行：嵌入、FAISS 索引与 LLM 均在本机，无云端 API key
- 主动回忆自测题：第二次 LLM 调用生成 A–D 题与带引用解析
- 内置 Recall@K 检索评估与 2D PCA 嵌入空间诊断

## 适用场景

- 对课程讲义提问并获得逐句可溯源的回答
- 根据课件自动生成选择题检验理解程度
- 评估嵌入/检索配置在标注问题集上的 Recall@K 表现
- 可视化查看课件嵌入空间的聚类结构

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: CiteDeck turns any folder of PDF slide decks (lectures, technical talks, training material)
> L26: - **Runs locally.** Embeddings (`all-MiniLM-L6-v2`), the FAISS index and the LLM
> L71: |`citedeck serve [--host H] [--port P] [--share]`|Launch the Gradio UI (Chat / PCA Maps / Evaluation tabs)|

## 星数曲线

```mermaid
xychart-beta
    title "olioDuan/CiteDeck 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-12-10 83 → 2026-12-12 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `58c24a5720b7` · [字段定义](../../DATASET.md)*
