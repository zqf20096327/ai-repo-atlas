# Ade-Adeleke/judge-checker

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**核验 LLM judge 可信度并修正其评分的评估工具库**

judge-checker 是一个 Python 库与 CLI 工具，用于校验 LLM judge 的评分质量：将 judge 已产出的 verdicts 与人工标签对比，输出 kappa、Krippendorff's alpha、95% CI 等一致性统计并生成 judge card（JSON/Markdown/HTML）。支持 pass/fail、有序（如 1-5）、名义类别与 pairwise（A/B/tie）四种量表，多标注者时与共识比较；probe 检查位置/长度/自偏好偏差；correct_pass_rate 按敏感度与特异度修正测试集通过率；reliability 报告 pass@k/pass^k；LLM judge 可经 YAML（LiteLLM 模型名）描述并运行，含 SQLite 缓存。面向运行评测的开发者，人工标签为校准前提。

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

- validate 支持四种量表（binary/ordinal/nominal/pairwise）与多标注者共识比较，输出含方法说明的 judge card
- estimate 一条命令完成 judge 运行、一致性与跨 run 稳定性检查及误差修正后的通过率
- probe 检查 position/length/self-preference 偏差；--fail-under-kappa 可接入 CI 门禁
- SQLite 缓存 judge 调用，同输入同种子产出字节一致的卡片

## 适用场景

- 上线评测流水线前核验 LLM judge 与人工标注的一致性
- 在 CI 中对 judge 质量设置 kappa 门槛自动拦截
- 用校准集修正 judge 在测试集上的偏差通过率
- 检查 judge 多次运行下判定结果是否稳定

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Check whether your LLM judge can be trusted, and correct the scores it produces.**
> L11: > a YAML file and get agreement, consistency across runs and a pass rate corrected for the
> L245: Describe the judge in a `judge.yaml`: the model (any LiteLLM model

## 星数曲线

```mermaid
xychart-beta
    title "Ade-Adeleke/judge-checker 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 79
    line [22, 26, 74, 74]
```

2026-12-19 22 → 2026-12-24 74（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `106cd72d88bd` · [字段定义](../../DATASET.md)*
