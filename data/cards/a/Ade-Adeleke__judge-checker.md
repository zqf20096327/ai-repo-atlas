# Ade-Adeleke/judge-checker

⭐ 170 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**校验 LLM judge 评分可信度并修正其偏差的评测工具**

面向已有 LLM 评测流程的开发者的 judge 质量校验库：将 judge 输出与人工标注比对，在二元、序数、名义与 pairwise 标度上计算 kappa、Krippendorff's alpha 等一致性指标与置信区间，通过 probe 检查位置、长度与自偏好偏差，多次运行检测一致性翻转率，并按敏感度/特异度修正原始通过率。输出 JSON/Markdown judge card、HTML 报告与 README 徽章；提供 Promptfoo、Inspect、DeepEval、MLflow 适配器，可经 GitHub Actions 门禁接入 CI。校验已保存的判定无需调用 LLM。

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

- judge-checker validate 支持二元/序数/名义/pairwise 标度与多标注者共识比对
- estimate/probe/reliability 子命令：一致性、位置与自偏好偏差、pass@k/pass^k
- correct_pass_rate 按敏感度/特异度修正测试集通过率并给出 Youden's J 门槛
- 适配器读取 Promptfoo、Inspect、DeepEval、MLflow 的既有 judge 结果

## 适用场景

- 上线前确认 LLM judge 与人工标注的一致性是否达标
- 在 CI 中用 kappa 门禁拦截 judge 质量退化的 PR
- 修正评测中 judge 虚高的原始通过率
- 检测 judge 对同一问题的多次判定是否翻转

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L15: > (`pip install "judge-checker[html]"`). Adapters read the judges you already run in Promptfoo,

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 97
    line [22, 26, 74, 72, 91]
```

2026-12-19 22 → 2026-12-27 91（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fcdda41e770c` · [字段定义](../../DATASET.md)*
