# Ade-Adeleke/judge-checker

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**核验 LLM 评测裁判可信度并修正其评分的工具**

面向已有 LLM-as-judge 评测流程的验证库：将裁判判定与人工标注对比，输出 judge card（JSON/Markdown），报告 kappa、Krippendorff's alpha、一致率及置信区间，支持 pass/fail、序数、名义、pairwise 四种量表与多标注者共识比较。核心机制包括 --fail-under-kappa 阈值门控、基于敏感度/特异度的通过率修正（correct_pass_rate）、多次运行一致性检查（check_consistency）与 SQLite 判定缓存。以 Python 包与 CLI 提供；当前 v0.1，位置偏差探测与序数/pairwise 修正尚未发布。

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

- validate 命令生成 judge card，支持 binary/ordinal/nominal/pairwise 量表
- correct_pass_rate 按裁判误差修正测试集通过率并给出区间
- check_consistency 多次运行测量判定翻转率与 Fleiss kappa
- SQLite 判定缓存，可断点续跑，同输入同种子输出逐字节一致

## 适用场景

- 上线前核验 LLM 裁判与人工标注的一致性
- CI 中用 kappa 阈值门控拦截不可信的评测裁判
- 修正裁判给出的偏差通过率
- 检测裁判多次运行输出是否稳定

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Check whether your LLM judge can be trusted, and correct the scores it produces.**
> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L193: - Binary pass/fail labels only. Correction for ordinal and pairwise labels is planned after

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 21 --> 27
    line [22, 26]
```

2026-12-19 22 → 2026-12-20 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4042127ef0b4` · [字段定义](../../DATASET.md)*
