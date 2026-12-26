# Ade-Adeleke/judge-checker

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**校验 LLM judge 是否可信并修正其评分的评测工具**

以 Python 库与 CLI 形式提供的 judge 校验工具：将已有 judge 判定与人工标注对比，计算 kappa、Krippendorff's alpha 等一致性指标与置信区间，支持 binary/ordinal/nominal/pairwise 四种量表及多标注者共识比较；可经 YAML 描述 judge 并统计跨运行一致性与修正后通过率，探测位置/长度/自偏好偏差。每次运行生成 judge card（JSON/Markdown），可转 HTML 报告或 shields.io 徽章，并提供 GitHub Actions 门禁工作流。正确率修正仅限二值标签。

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

- 与人工标注的一致性校验（kappa/alpha，含 95% CI），支持四种量表与多标注者
- 基于灵敏度/特异度修正 judge 的原始通过率，含 Youden's J 护栏
- judge card 输出 JSON/Markdown/HTML/README badge，同输入同种子产出逐字节一致
- 适配 Promptfoo、Inspect、DeepEval、MLflow 中已有 judge，提供 pass@k/pass^k 与 GitHub Actions 门禁

## 适用场景

- 上线前用人工标注校验 LLM judge 是否可信
- 在 CI 中按 kappa 阈值门禁拉取请求
- 修正 judge 评估得到的偏置通过率
- 检测 judge 的跨运行一致性与位置/长度偏差

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L15: > (`pip install "judge-checker[html]"`). Adapters read the judges you already run in Promptfoo,
> L16: > Inspect, DeepEval and MLflow (`judge_checker.adapters`). For agents, `judge-checker reliability`

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 17 --> 79
    line [22, 26, 74, 72]
```

2026-12-19 22 → 2026-12-26 72（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ca451683aba2` · [字段定义](../../DATASET.md)*
