# EuroEval/EuroEval

⭐ 206 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/EuroEval/EuroEval) · [官网](https://euroeval.com) · 个人维护

**欧洲语言模型评测基准框架与排行榜**

欧洲语言模型评测框架（前身为 ScandEval），维护公开排行榜。评测数据集由 src/scripts/dataset_creation 下的脚本生成，可通过 uv 运行对应脚本复现。社区可通过贡献指南参与修复缺陷、添加功能与数据集，另设志愿者 GPU worker 机制运行社区评测节点。项目受多家机构赞助评测所用模型 API 额度，并提供 BibTeX 引用信息与两篇论文链接。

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

- 欧洲语言模型评测框架，前身为 ScandEval
- 评测数据集脚本可复现（uv 运行生成脚本）
- 社区志愿者 GPU worker 机制与数据集贡献指南
- 提供两篇论文与 BibTeX 引用条目

## 适用场景

- 评测语言模型在欧洲多语言任务上的表现
- 复现或扩展评测数据集
- 为基准贡献新数据集或运行评测 worker

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: ### The robust European language model benchmark
> L337: - **Volunteer GPU workers**: See the volunteer worker guide
> L339: - **Adding datasets**: If you're interested in adding a new dataset to EuroEval, we have

## 星数曲线

```mermaid
xychart-beta
    title "EuroEval/EuroEval 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-21", "2026-12-05"]
    y-axis "stars" 201 --> 207
    line [203, 202, 204, 205, 206, 206]
```

2026-11-02 203 → 2026-12-05 206（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `31dd36cd0d8c` · [字段定义](../../DATASET.md)*
