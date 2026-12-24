# Ade-Adeleke/judge-checker

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**检验 LLM judge 可信度并校正其评分的 CLI/Python 工具**

judge-checker 是一个验证 LLM 评审（judge）质量的工具：将 judge 输出与人工标签对齐，计算 kappa、Krippendorff's alpha 等一致性统计量与置信区间，支持二元/序数/名义/A-B-tie 成对四种量表，多标注者时与共识比较；probe 检查位置/长度/自偏好偏差，estimate 命令基于校准集的敏感度/特异度校正测试集通过率（含可靠性与守门阈值，可接入 CI）。输出 JSON/Markdown judge card 与 HTML 报告，结果与种子可复现。面向构建 LLM 评测流水线的开发者。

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

- validate 命令对照人工标签计算一致性统计量与 95% 置信区间
- correct_pass_rate 按敏感度/特异度校正 judge 原始通过率并给出区间
- probe 检查位置、长度与自偏好偏差；check_consistency 检查跨运行一致性
- 每次运行产出 judge card（JSON/Markdown），可渲染为 HTML 报告

## 适用场景

- 上线前验证评测流水线中 LLM judge 与人工标注的一致性
- 在 CI 中设置 kappa 阈值门槛，不达标即构建失败
- 用校准集人工标签校正 judge 给出的通过率
- 检测 judge 是否存在位置或长度偏好等偏差

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Check whether your LLM judge can be trusted, and correct the scores it produces.**
> L11: > a YAML file and get agreement, consistency across runs and a pass rate corrected for the
> L12: > judge's error rate from one command (`judge-checker estimate`). `judge-checker probe` checks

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9d3cb00f5357` · [字段定义](../../DATASET.md)*
