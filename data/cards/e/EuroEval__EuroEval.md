# EuroEval/EuroEval

⭐ 206 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EuroEval/EuroEval) · [官网](https://euroeval.com) · 个人维护

**欧洲语言模型评测基准框架与排行榜**

前身为 ScandEval 的欧洲语言模型基准框架，对 LLM 与 NLP 模型在欧洲多语言数据集上进行评测，并维护公开排行榜。数据集由 src/scripts/dataset_creation 下的脚本生成，可复现；评测通过 Python 包安装使用，社区可贡献新数据集，并可运行志愿 GPU 评测 worker。论文引用信息以 BibTeX 提供，维护者为个人（Dan Saattrup Smart）。安装与用法详见其文档站点。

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

- 覆盖欧洲多语言的 LLM/NLP 评测框架
- 评测数据集由脚本生成，可复现
- 维护公开排行榜并接受社区新增数据集
- 提供社区志愿 GPU 评测 worker 机制

## 适用场景

- 评测语言模型在欧洲多语言任务上的表现
- 查看排行榜比较各模型成绩
- 为社区贡献新的评测数据集
- 运行社区评测 worker 参与 GPU 评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: ### The robust European language model benchmark
> L351: - **Volunteer GPU workers**: See the volunteer worker guide
> L353: - **Adding datasets**: If you're interested in adding a new dataset to EuroEval, we have

## 星数曲线

```mermaid
xychart-beta
    title "EuroEval/EuroEval 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-12-17"]
    y-axis "stars" 203 --> 207
    line [204, 205, 206, 206]
```

2026-11-18 204 → 2026-12-17 206（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `444312ddec54` · [字段定义](../../DATASET.md)*
