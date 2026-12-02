# MrRezaeiUofT/AMG-RAG

⭐ 46 · Python · NOASSERTION · 推送 2026-11-14 · [GitHub](https://github.com/MrRezaeiUofT/AMG-RAG) · [官网](https://arxiv.org/abs/2502.13010) · 个人维护

**为医学问答自动构建并更新医学知识图谱的 Agentic Graph-RAG 框架**

AMG-RAG 是一个医学问答框架：从医学文献中做实体抽取（带 1-10 相关度打分）、构建双向关系的知识图谱，检索 PubMed、Wikipedia 与向量库证据，经链式推理合成最终答案并给出置信度解释；支持实时更新图谱以纳入最新医学研究。面向医学 QA 研究者，需要 Python 3.8+ 与 OpenAI API key（或本地 Ollama 推理），基于 LangChain/LangGraph 与 NetworkX 构建，输入为 JSONL 格式的问答数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动构建并持续更新医学知识图谱，带置信度打分
- 多源证据检索：PubMed、Wikipedia 与向量库语义搜索
- 链式推理与多证据整合生成带解释的答案
- 支持 OpenAI API 或本地 Ollama 两种模型后端

## 适用场景

- 在 MEDQA、MEDMCQA 等基准上做医学问答实验
- 将最新医学文献动态纳入知识图谱
- 构建可解释的医学 RAG 问答系统

## 场景标签

`RAG` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L9: **AMG-RAG (Agentic Medical Graph-RAG)** is a comprehensive framework that automates the construction and continuous 
> L63: ### 6. Final Answer Generation
> L132: # Local Ollama

## 星数曲线

```mermaid
xychart-beta
    title "MrRezaeiUofT/AMG-RAG 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-02"]
    y-axis "stars" 42 --> 47
    line [44, 43, 45, 46, 46]
```

2026-10-30 44 → 2026-12-02 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `22820743cf3c` · [字段定义](../../DATASET.md)*
