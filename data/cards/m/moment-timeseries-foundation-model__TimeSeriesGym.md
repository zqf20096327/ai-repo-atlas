# moment-timeseries-foundation-model/TimeSeriesGym

⭐ 55 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/moment-timeseries-foundation-model/TimeSeriesGym) · 组织维护

**评测 AI agent 时序 ML 工程能力的基准框架**

面向时间序列机器学习工程挑战的 AI agent 评测框架：包含来自 23 个数据源的 33 个挑战，覆盖 8 类时序问题与 15 个以上领域。提供 CLI 完成数据集准备、提交评分、超参搜索与特征增强评测、LLM-as-a-judge 代码合理性检查；支持 AIDE、ResearchAgent、OpenHands 等多种 agent 脚手架，提供 Docker 可复现评测环境。按 Kaggle 奖牌规则评分；运行需 Python 3.11+、8GB 内存与数据集下载的网络访问，Kaggle 挑战需接受竞赛规则并使用指定版本的 Kaggle API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个挑战、23 个数据源、8 类时序问题的基准集
- CLI 支持 prepare/grade/judge 等评测命令
- LLM-as-a-judge 检测代码是否为真实建模尝试
- 提供 Docker 环境与 TimeSeriesGym-Lite 子集

## 适用场景

- 评测 agent 在时序 ML 工程任务上的能力
- 按 Kaggle 奖牌阈值对比 agent 提交结果
- 为扩展基准添加新的挑战任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: TimeSeriesGym is a comprehensive benchmarking framework for evaluating AI agents on time series machine learning eng
> L90: |`judge`|Run LLM-as-a-judge evaluation on artifacts|
> L213: The `evaluate-reasonableness` command uses an LLM-as-a-judge and simple rule-based heuristics to determine whether

## 星数曲线

```mermaid
xychart-beta
    title "moment-timeseries-foundation-model/TimeSeriesGym 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-12", "2026-11-28", "2026-12-07"]
    y-axis "stars" 52 --> 56
    line [53, 54, 55, 55]
```

2026-11-07 53 → 2026-12-07 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8a57c964bf41` · [字段定义](../../DATASET.md)*
