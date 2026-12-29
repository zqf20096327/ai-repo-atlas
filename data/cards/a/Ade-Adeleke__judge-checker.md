# Ade-Adeleke/judge-checker

⭐ 170 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**校验 LLM judge 是否可信并修正其评分的评测库**

面向已在使用 LLM 评审（judge）做评测的团队：将 judge 判定与人工标注对齐，计算 kappa、Krippendorff's alpha 等一致性指标及置信区间，输出 JSON/Markdown 的 judge card；支持 pass/fail、序数、名义与 pairwise（A/B/tie）量表及多标注者共识对比；可按 YAML 描述 judge 后用 estimate 命令得到一致性、跨次运行一致性与经错误率校正的通过率；probe 检查位置、长度与自偏好偏差；提供 GitHub Actions 门禁与 shields.io 徽章。经 pip 安装，CLI 与 Python API 两种用法。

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

- validate 命令对比 judge 与人工标注，支持 4 种量表与多标注者共识
- correct_pass_rate 按灵敏度/特异度校正 judge 原始通过率并给出区间
- adapters 读取 Promptfoo、Inspect、DeepEval、MLflow 中已有的 judge
- GitHub Actions 工作流按 kappa 门禁拦截 PR 并生成 README 徽章

## 适用场景

- 上线前验证 LLM judge 与人工标注的一致程度
- 在 CI 中按 kappa 阈值对评测门禁把关
- 校正 judge 的原始 pass rate 偏差
- 检测 judge 的位置/长度/自偏好偏差

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L18: > (`pip install "judge-checker[html]"`). Adapters read the judges you already run in Promptfoo,
> L19: > Inspect, DeepEval and MLflow (`judge_checker.adapters`). For agents, `judge-checker reliability`

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8 --> 184
    line [22, 26, 74, 72, 91, 170, 170]
```

2026-12-19 22 → 2026-12-29 170（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `980dfc3706de` · [字段定义](../../DATASET.md)*
