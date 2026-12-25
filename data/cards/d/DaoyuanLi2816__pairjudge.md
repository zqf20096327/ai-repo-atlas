# DaoyuanLi2816/pairjudge

⭐ 172 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DaoyuanLi2816/pairjudge) · [官网](https://daoyuanli2816.github.io/pairjudge/) · 个人维护

**以 Python 库形式提供 A/B/tie 成对 LLM 裁判的训练与推理**

pairjudge 读取一条 prompt 与两个回答，输出 A 胜/B 胜/平局概率、内容保留诊断与可选双向打分。机制包括预算感知的多轮打包（balanced_v2，截断与丢弃轮次显式报告）、交换顺序去偏（swap-averaging）与温度校准（fit_temperature/fit_swap_temperature 及 ECE/Brier 指标）。方法源自 LMSYS Chatbot Arena Kaggle 竞赛第 4 名方案。支持三分类训练与教师-学生蒸馏；随附 Qwen2.5-0.5B 微调示例模型，作者声明其未经竞赛奖牌背书，不用于高风险决策。MIT 代码，示例权重 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交换顺序打分求平均的 swap 去偏诊断
- 预算感知多轮打包：显式报告截断与丢轮，保留字段内容 token
- 后验温度校准（单次与 swap 感知）与 ECE/MCE/Brier 诊断
- 三分类训练与软标签蒸馏管线（CE/KL 分组归一化）

## 适用场景

- 对自己的偏好标注数据训练成对偏好裁判
- 批量给 prompt-回答对打 A/B/平局分数并保留诊断
- 在本地 CPU 上实验小型成对裁判模型与校准流程

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L10: `pairjudge` compares a prompt and two responses, returning **A wins / B wins / tie** probabilities, retained-conten
> L12: The methods originated in the **4th-place, gold-medal solution** to LMSYS — Chatbot Arena Human Preference Predicti

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/pairjudge 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 170 --> 173
    line [171, 172, 172]
```

2026-11-26 171 → 2026-12-25 172（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ccf5dd54a536` · [字段定义](../../DATASET.md)*
