# EuroEval/EuroEval

⭐ 208 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EuroEval/EuroEval) · [官网](https://euroeval.com) · 个人维护

**欧洲语言模型基准评测框架与排行榜**

前身名为 ScandEval 的欧洲语言模型评测框架，对语言模型在欧洲多语言 NLU 任务上的表现进行基准评测，并维护公开排行榜。README 提供评测数据集的生成与复现脚本（位于 src/scripts/dataset_creation，用 uv 运行），安装与使用说明指向外部文档。评测工作依赖社区志愿 GPU worker，并接受 Google/OpenAI/Azure OpenAI 等提供的额度赞助以评测闭源模型。附有两篇论文的引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖欧洲多语言的 LLM 基准评测框架（前身为 ScandEval）
- 提供数据集生成与复现脚本（uv 运行）
- 维护公开排行榜，社区志愿 GPU worker 参与评测
- 有 encoder vs decoder 多语言 NLU 对比的配套论文

## 适用场景

- 评估语言模型在欧洲各语言任务上的表现
- 复现评测数据集或为框架添加新数据集
- 查询欧洲语言模型的公开排行榜结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: ### The robust European language model benchmark
> L31: All datasets used in this project are generated using the scripts located in the
> L375: - **Volunteer GPU workers**: See the volunteer worker guide

## 星数曲线

```mermaid
xychart-beta
    title "EuroEval/EuroEval 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 205 --> 209
    line [206, 207, 208, 208]
```

2026-11-27 206 → 2026-12-26 208（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `246f81ea1274` · [字段定义](../../DATASET.md)*
