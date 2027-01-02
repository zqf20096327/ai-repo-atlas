# DataScienceUIBK/RETECO

⭐ 13 · Python · 推送 2026-12-24 · [GitHub](https://github.com/DataScienceUIBK/RETECO) · [官网](https://datascienceuibk.github.io/RETECO/) · 组织维护

**SemEval-2027 推理导向检索共享任务的数据与基线工具包**

SemEval-2027 Task 1 的官方仓库，提供面向时间与对话推理的检索评测：24 个领域、216 万文档的检索语料，划分为时间检索（Track 1）与对话检索（Track 2）等 5 个子赛道。数据经 Hugging Face 分发（v1.1 约 3.2 GB），附带 BM25 基线、pytrec_eval 评分器、提交格式检查器与确定性构建脚本。语料源自 TEMPO 与 RECOR 两个上游基准；测试集单独保留不公开。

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

- 24 个领域、2.16M 文档的训练/开发数据，70/30 固定种子划分并附带 gold qrels
- 5 个子赛道（时间检索、步进检索、对话检索、gold-passage 生成、完整 RAG）
- starter_kit 提供 BM25 基线、官方评分器、格式检查与数据构建脚本
- 样例数据包展示记录与提交格式，并锚定上游数据集版本

## 适用场景

- 报名参加 SemEval-2027 推理检索任务并本地复现官方指标
- 为时间约束与多轮对话场景构建和评测检索系统
- 基于 TEMPO/RECOR 语料开展检索与 RAG 研究

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L10: SemEval-2027 Task 1
> L76: The official train/dev release is on Hugging Face:

## 星数曲线

```mermaid
xychart-beta
    title "DataScienceUIBK/RETECO 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-13", "2026-12-25", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-05 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c336dceafa2a` · [字段定义](../../DATASET.md)*
