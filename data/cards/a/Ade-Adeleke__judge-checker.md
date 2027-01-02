# Ade-Adeleke/judge-checker

⭐ 385 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**给开发者核验 LLM 评判结果可信度并校正评分的工具**

面向已有 LLM 评测流水线的团队：将机器评判的判定与人工标注对齐，计算 kappa、Krippendorff's alpha 等一致性指标与置信区间，输出包含警告与方法说明的 judge card（JSON/Markdown/HTML）。支持 pass/fail、序数、名义与成对（A/B/tie）四种量表，可对比多名标注者的共识与天花板；另提供位置/长度/自我偏好偏差探查、按评判错误率校正的 pass rate，以及 agent 重复试验的 pass@k/pass^k 统计。提供 GitHub Action 与 --fail-under-kappa 门禁，可拦截不达标的评判。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种量表（binary/ordinal/nominal/pairwise）的一致性校验与置信区间
- judge card 输出 JSON/Markdown/HTML，支持 shields.io README 徽章
- GitHub Action 门禁：kappa 低于阈值时使 CI 失败
- correct_pass_rate 按评判敏感度/特异度校正测试集通过率

## 适用场景

- 上线 LLM-as-judge 评测前验证其与人工标注的一致性
- 在 CI 中用 kappa 阈值门禁约束评判质量
- 检查评判模型是否存在位置、长度或自我偏好偏差
- 用人工标注校准集校正测试集的通过率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L18: > (`pip install "judge-checker[html]"`). Adapters read the judges you already run in Promptfoo,
> L19: > Inspect, DeepEval and MLflow (`judge_checker.adapters`). For agents, `judge-checker reliability`

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 9 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 319
    line [22, 26, 74, 72, 91, 170, 291, 292, 292]
```

2026-12-19 22 → 2027-01-02 292（+270）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2360d706d163` · [字段定义](../../DATASET.md)*
