# Ade-Adeleke/judge-checker

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**验证 LLM 评审打分可信度并校正分数的评测工具**

针对 LLM-as-judge 评测流程的核查工具：将评审输出与人工标注对比，计算一致性指标（Cohen's/加权 kappa、Krippendorff's alpha）、跨运行稳定性（flip rate、Fleiss kappa）以及基于灵敏度/特异度的校正通过率，并输出 JSON/Markdown 格式的 judge card。支持 pass/fail、序数、名义与 pairwise（A/B/tie）四种标度及多标注者共识比较，可通过 YAML 描述任意 LiteLLM 模型作为评审，带 SQLite 结果缓存与 CI 门槛（--fail-under-kappa 退出码）。pip 安装，提供 CLI 与 Python API；序数/pairwise 标签的分数校正尚在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- validate/estimate 命令生成 judge card（JSON 与 Markdown）
- 校正通过率基于灵敏度/特异度，采用 adjusted Wald 区间
- 跨运行一致性检查：flip rate 与 Fleiss kappa，带 SQLite 缓存与断点续跑
- CI 门控：kappa 低于阈值时退出码 1，同输入同种子输出逐字节一致

## 适用场景

- 上线 LLM 评审前核对其与人工标注的一致性
- 在 CI 中对评测流水线设置 kappa 质量门槛
- 校准测试集上修正评审给出的偏高/偏低通过率
- 检测评审对同一问题多次打分是否稳定

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L11: > a YAML file and get agreement, consistency across runs and a pass rate corrected for the
> L242: Describe the judge in a `judge.yaml`: the model (any LiteLLM model

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 17 --> 79
    line [22, 26, 74]
```

2026-12-19 22 → 2026-12-23 74（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0761a306ceb5` · [字段定义](../../DATASET.md)*
