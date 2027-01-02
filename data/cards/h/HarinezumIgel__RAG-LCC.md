# HarinezumIgel/RAG-LCC

⭐ 38 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HarinezumIgel/RAG-LCC) · [官网](https://harinezumigel.github.io/RAG-LCC/) · 个人维护

**本地 RAG 实验平台：定位与调试检索失败原因**

RAG-LCC 是面向研究者、工程师和学习者的实验性本地 RAG 实验室，用于探究 RAG 管线为何成功或失败。由四个应用组成流水线：DocClassify 做文档分类与语义压缩，RAGLoad 构建四类并行索引（向量、BM25、实体图、正则），RAGChat 提供多轮对话与调试，RAGChatService 集成 Open WebUI。每轮输出启发式置信度分解，几乎所有行为都是配置项，可在对话中实时切换编排流程。定位为洞察工具而非生产级 RAG，状态标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每轮输出启发式置信度分解（C_heuristic 等六项指标）
- 四种并行索引：ChromaDB 向量、BM25、实体共现图、正则动词/名词索引
- 对话中输入 flow 即可修改编排流程，无需重启或改文件
- 七种分块策略按文档自然结构切分，含合规过滤链

## 适用场景

- 在小语料上对比不同检索策略并量化评估效果
- 调试多轮对话中的指代漂移与上下文组装失败
- 在受限或普通硬件上本地运行 RAG 实验
- 索引用 SQL 过滤 CSV 决定哪些文档入库

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L57: **RAG‑LCC is an experimental Retrieval‑Augmented Generation (RAG) lab focused on understanding and controlling retr
> L73: Short: If you want to understand *why* your RAG fails, RAG-LCC gives you a playground to experiment with the parame

## 星数曲线

```mermaid
xychart-beta
    title "HarinezumIgel/RAG-LCC 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2027-01-02"]
    y-axis "stars" 34 --> 39
    line [35, 37, 38, 38]
```

2026-12-03 35 → 2027-01-02 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cd1c1137402f` · [字段定义](../../DATASET.md)*
