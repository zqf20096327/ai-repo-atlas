# datasciapps/safety-stats

⭐ 47 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/datasciapps/safety-stats) · 组织维护

**为 pass/fail 式 LLM 评估计算置信区间与判定结论**

一个 Python 包，针对 pass/fail 型 LLM 评估输出失败率的置信区间：读取 Inspect AI 日志或任意 harness 产出的 rollout 文件（实验性），支持模型与 harness 版本比较、评估前规划所需 rollout 数量、以及基于人类标注或声明准确率修正 LLM judge 的误分类。按预先声明的可接受/不可接受阈值输出 PASS/FAIL/INCONCLUSIVE 判定，报告为确定性 JSON/Markdown/CSV/HTML 并附校验和。纯统计函数也可脱离 Inspect 独立使用。面向做安全/可靠性/能力评估的团队，示例无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 失败率的精确有限样本置信区间（Clopper–Pearson、KL/Chernoff、empirical-Bernstein 等）
- 评估前规划：零失败与固定预算下所需 rollout 数量计算
- LLM judge 误分类校正与声明式 judge 面板（any/all/majority 组合）
- 确定性 JSON/Markdown/CSV/HTML 报告，含解析后的计划与校验和

## 适用场景

- 安全评估后判断失败率上限是否低于声明阈值
- 比较两个模型或两个 harness 版本的失败率差异
- 在花费算力前规划评估需要多少次 rollout
- 用人类标注校正 LLM-as-a-judge 的评分偏差

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4:  Confidence intervals, model comparisons, rollout planning and LLM-judge correction
> L29: - **It works on what you have.** It reads Inspect AI logs, and
> L35:  benchmarks, it gives confidence intervals for failure rates, compares models and harness

## 星数曲线

```mermaid
xychart-beta
    title "datasciapps/safety-stats 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 48
    line [35, 43, 44, 45, 46, 47, 47]
```

2026-12-18 35 → 2027-01-02 47（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f76d1d31b00c` · [字段定义](../../DATASET.md)*
