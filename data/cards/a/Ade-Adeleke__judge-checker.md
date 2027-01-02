# Ade-Adeleke/judge-checker

⭐ 292 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**校验 LLM 评审分是否可信并纠正其分数**

一个用于验证 LLM judge 可靠性的 Python 工具：将 judge 的判定与人工标注对比，计算 kappa、Krippendorff's alpha 等一致性指标及置信区间，支持 binary、ordinal、nominal、pairwise 四种量表和多标注人共识对比。通过 YAML 描述的 judge 可做跨次运行一致性检查与偏差探测（位置/长度/自偏好），并按 judge 的灵敏度与特异度对通过率做校正。输出 JSON/Markdown judge card、HTML 报告与 shields.io 徽章，提供 CLI、Python API、GitHub Action 门禁，适配 Promptfoo、Inspect、DeepEval、MLflow。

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

- validate 命令支持 binary/ordinal/nominal/pairwise 四种量表与多标注人共识对比
- probe 检查 judge 的位置、长度与自偏好偏差
- 按 judge 灵敏度/特异度校正测试集通过率（correct_pass_rate）
- 提供 GitHub Action 按 kappa 阈值门禁 PR，输出 judge card、HTML 报告与 README 徽章

## 适用场景

- 上线前验证评估系统里 LLM judge 与人工标注的一致性
- 在 CI 中按 kappa 阈值拦截 judge 质量退化的 PR
- 对 agent 重复试验计算 pass@k 与 pass^k 可靠性
- 接入 Promptfoo/Inspect/DeepEval/MLflow 已有 judge 结果做校验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: **Check whether your LLM judge can be trusted, and correct the scores it produces.**
> L11: > `pip install "judge-checker[llm]"` to run LLM judges. Validate a judge you have already run
> L18: > (`pip install "judge-checker[html]"`). Adapters read the judges you already run in Promptfoo,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `59c3f7d807f2` · [字段定义](../../DATASET.md)*
