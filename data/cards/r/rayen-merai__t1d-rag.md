# rayen-merai/t1d-rag

⭐ 5 · Python · 推送 2026-12-03 · [GitHub](https://github.com/rayen-merai/t1d-rag) · 个人维护

**基于单篇论文的本地 1 型糖尿病 RAG 问答机器人**

以一篇研究论文（Nature Reviews Diseases Primers 2017）为唯一知识来源的 RAG 聊天机器人：ingest.py 提取 PDF 文本、分块并存入 ChromaDB，检索最相似的 6 个片段后由本地 LLM（Qwen 2.5 via Ollama）仅依据片段作答，并附页码引用。支持法语/英语提问，法语回答。提供终端聊天与 Streamlit Web 两种界面，全程本地运行无需 API key。README 声明仅用于教育目的，非医疗建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单篇论文为唯一来源，回答附页码引用
- 通过 Ollama 本地运行 LLM，无需 API key
- 法语/英语检索提问
- 终端聊天与 Streamlit Web 应用两种界面

## 适用场景

- 离线环境下查询 1 型糖尿病论文内容
- 以法语向本地知识库提问并核对页码出处
- 学习 RAG 流水线的最小实现示例

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A Retrieval-Augmented Generation (RAG) chatbot that answers questions about type 1 diabetes
> L17: 3. A local LLM (Qwen 2.5 via Ollama) writes the answer from those chunks only.

## 星数曲线

```mermaid
xychart-beta
    title "rayen-merai/t1d-rag 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-07 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7caea2191a01` · [字段定义](../../DATASET.md)*
