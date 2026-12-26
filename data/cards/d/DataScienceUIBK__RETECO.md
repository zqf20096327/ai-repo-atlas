# DataScienceUIBK/RETECO

⭐ 13 · Python · 推送 2026-12-24 · [GitHub](https://github.com/DataScienceUIBK/RETECO) · [官网](https://datascienceuibk.github.io/RETECO/) · 组织维护

**SemEval-2027 推理型检索评测任务的数据与基线套件**

RETECO 是被 SemEval-2027 接纳的共享任务（Task 1），面向需要推理证据适用时序与对话已确立内容的检索。发布 24 个领域、约 216 万文档的训练/开发数据（Hugging Face），含 TREC qrels；分两个赛道：时序检索（TEMPO，13 领域）与会话检索（RECOR，11 领域）。提供 starter kit：BM25 基线、pytrec_eval 评分器、提交格式检查器与确定性构建脚本，本地评分用与排行榜相同的 nDCG@10 指标。最终测试集不公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2.16M 文档、24 领域的 train/dev 数据与 gold judgments 一次下载
- 5 个子赛道：时序、逐步、会话、gold-passage 生成、完整会话 RAG
- starter kit 含 BM25 基线、官方 pytrec_eval 评分器与格式检查器
- 数据按文本（CC BY-SA 4.0）与标注（CC BY 4.0）双许可发布

## 适用场景

- 为 SemEval-2027 Task 1 构建并本地评分检索系统
- 用 BM25 基线对照自己的推理型检索方法
- 研究时序敏感与多轮会话检索的数据集需求

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L5: ### A SemEval-2027 Shared Task on Reasoning-Oriented Retrieval
> L10: SemEval-2027 Task 1
> L36: |**30 Aug 2026**|🚀|**Training and development data released.** All 24 domains, 2.16M documents, 70/30 train/dev spl

## 星数曲线

```mermaid
xychart-beta
    title "DataScienceUIBK/RETECO 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-13", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-05 10 → 2026-12-26 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c25e95ee1208` · [字段定义](../../DATASET.md)*
