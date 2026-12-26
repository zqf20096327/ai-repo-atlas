# opencodeiiita/RAGUnderPressure

⭐ 3 · Python · 推送 2026-12-25 · [GitHub](https://github.com/opencodeiiita/RAGUnderPressure) · 组织维护

**教学项目：基于 NCERT 生物教材构建并评估 RAG 检索**

IIIT Allahabad GeekHaven OpenCode 面向初学者的 RAG 实践项目：参与者构建检索环节，尝试不同章节切分与段落排序方法，使用 Starter Pack 工具提取页面文本、校验结果并计算 Page Recall@K。数据集为 11-12 年级 32 章、480 页的 NCERT 生物 PDF（需单独下载），附带 60 题基准与 gold 标签用于评估，并提供学习资源链接。项目不含具体检索算法实现，由参与者自行补充。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 章 NCERT 生物教材数据集，480 页，每页含官方 Page ID 可溯源
- Starter Pack 提供 Python 工具：页面文本提取、结果校验、Page Recall@K 度量
- 60 题 NCERT 生物基准用于检索效果评估
- 提供合成示例，可在不下载数据集的情况下试用

## 适用场景

- 学习 RAG 系统中文档切分与检索排序的实践
- 用 Page Recall@K 量化比较不同检索策略
- 教学场景中演示检索质量对生成回答的影响

## 场景标签

`RAG` `模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L9: In this beginner-friendly project, you build the search step. Try different ways to split chapters, rank passages an
> L11: ## Dataset
> L19: The Python 3.12.10 utilities extract page text, validate passages and ranked results, and measure **Page Recall@K**

## 星数曲线

```mermaid
xychart-beta
    title "opencodeiiita/RAGUnderPressure 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-17 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `74c5fc00dbd5` · [字段定义](../../DATASET.md)*
