# CoDS-GCS/Chatty-KG

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CoDS-GCS/Chatty-KG) · [官网](https://doi.org/10.1145/3786632) · 组织维护

**基于知识图谱的多智能体对话问答系统（无需微调）**

一个面向研究者的多智能体问答系统：LLM 智能体在对话中跟踪上下文、链接实体与关系并生成 SPARQL 查询，从而对知识图谱进行问答，无需微调图也无需预处理。论文发表于 SIGMOD 2026，README 给出 GPT-4o 下 DBLP 数据集的 F1 结果及运行方式：需克隆仓库、Conda 环境（Python ≥3.10）、pip 安装依赖，下载 wiki-news-300d 词向量并启动相似度模块服务器，再以 Python 模块调用回答 JSON 文件中的问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体系统：对话跟踪、实体/关系链接、SPARQL 查询生成
- 无需微调、无需图预处理
- 提供 Python 模块接口（ChattyKG.ask）批量回答问题
- README 给出 DBLP/MAG 数据集上的性能数据与论文引用

## 适用场景

- 对学术或科学知识图谱进行对话式查询
- 批量处理 JSON 格式的问题列表并获取图谱答案
- 复现论文中的知识图谱问答实验

## 场景标签

`多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: Chatty-KG is a multi-agent system that answers questions over a knowledge graph in a conversation. Its LLM agents tr
> L5: **Paper:** Chatty-KG: A Multi-Agent AI System for On-Demand Conversational Question Answering over Knowledge Graphs,

## 星数曲线

```mermaid
xychart-beta
    title "CoDS-GCS/Chatty-KG 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2027-01-01 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8584bb41980d` · [字段定义](../../DATASET.md)*
