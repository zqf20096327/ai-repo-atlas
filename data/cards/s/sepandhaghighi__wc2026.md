# sepandhaghighi/wc2026

⭐ 10 · Python · MIT · 推送 2026-07-30 · [GitHub](https://github.com/sepandhaghighi/wc2026) · 个人维护

**用多个 LLM 预测世界杯 2026 比赛并排名的基准工具**

以 FIFA World Cup 2026 比赛预测为任务的 LLM 基准项目：向各模型提供相同的近期国际比赛结果、FIFA 排名、洲际与主办国数据，经 Cloudflare Workers AI 生成比赛胜平负与比分概率，并保存完整推理会话以便复现。附带评估管线，将预测与官方赛果比对，计算结果准确率、精确比分、进球 MAE、Brier Score、Log Loss 等指标并生成跨模型排行榜。需 Python 3.10+ 与 Cloudflare 账号；README 声明预测不构成投注建议。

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

- 多模型在相同提示与数据条件下生成比赛预测
- 保存完整推理会话（Memor session）以复现与溯源
- 评估管线覆盖 6 项准确率与概率校准指标
- 支持小组赛与淘汰赛两种预测模式

## 适用场景

- 比较不同 LLM 在同一预测任务上的输出质量
- 教学或研究中演示概率校准与评估指标
- 扩展 MODEL_LIST 接入更多 Workers AI 模型做实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: This project benchmarks Large Language Models (LLMs) on FIFA World Cup 2026 match prediction tasks.
> L11: The benchmark includes an evaluation pipeline that compares model predictions against official match results and ge

## 星数曲线

```mermaid
xychart-beta
    title "sepandhaghighi/wc2026 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-12-10 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `836d1438cd21` · [字段定义](../../DATASET.md)*
