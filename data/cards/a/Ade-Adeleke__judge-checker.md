# Ade-Adeleke/judge-checker

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Ade-Adeleke/judge-checker) · [官网](https://judge-checker.dev/) · 个人维护

**检验 LLM 评分是否可信并校正其评分的评测校验工具**

面向已有 LLM-as-judge 评测流程的校验库：以人类标注为基准，计算 judge 与人的一致性（Cohen/加权 kappa、Krippendorff's alpha）与跨次运行一致性（flip rate、Fleiss kappa），支持 pass/fail、序数、名义与 pairwise 四种量表及多标注者共识；按 judge 误差率校正测试集通过率，并输出含置信区间的 judge card（JSON/Markdown/HTML/badge）。提供 validate/estimate/probe/report 等 CLI 子命令与 Python API，可经 --fail-under-kappa 接入 CI 门禁；带 [llm]/[html] 可选扩展。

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

- validate 命令对四种量表与多标注者场景计算一致性统计与置信区间
- 按灵敏度/特异度校正 judge 的原始通过率并给出区间与样本量建议
- probe 子命令检查 judge 的位置/长度/自偏好偏差
- adapters 读取 Promptfoo、Inspect、DeepEval、MLflow 中的既有 judge 结果

## 适用场景

- 把 judge 卡片与 kappa 门禁接入 CI，防止评分质量回退
- 校准 LLM judge 后修正测试集上的通过率偏差
- 检查 judge 在重复运行下的判分稳定性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Every eval tool asks an LLM for a score. judge-checker tells you whether to believe it.
> L11: > a YAML file and get agreement, consistency across runs and a pass rate corrected for the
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0bc21250f5af` · [字段定义](../../DATASET.md)*
