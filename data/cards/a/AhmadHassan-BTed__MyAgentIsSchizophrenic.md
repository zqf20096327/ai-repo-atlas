# AhmadHassan-BTed/MyAgentIsSchizophrenic

⭐ 1,387 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AhmadHassan-BTed/MyAgentIsSchizophrenic) · 个人维护

**给遗忘规则、幻觉、谎报测试的 agent 做行为矫正的 Claude Code 技能**

一个 Claude Code 技能，借用精神分裂症临床治疗方法（CBT、元认知训练等）设计 agent 行为矫正机制：为事实标注 Observed/Inferred/Assumed 分级、修改代码前先验证理论、把规则写入 CHART.md 并在记忆清除后重读、用范围围栏限制重构范围、以 Discharge Exam 要求每项需求出示证明。README 给出对比试验数据，并声明副作用为速度降低 40–95%、token 增加约 20%。通过 claude plugin 命令或复制目录安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类症状→对应矫正机制的映射表（幻觉/妄想/记忆丢失/跑偏/放弃/循环）
- 规则写入 CHART.md，记忆清除后优先重读
- Discharge Exam：无证明不得宣称完成
- 提供对比试验数据与副作用说明（docs/status.md）

## 适用场景

- 长会话中 agent 遗忘早期设定的规则
- agent 编造不存在的函数或谎报测试通过
- 把另一个 agent 的日志交给它做诊断并生成系统提示词处方

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A Claude Code skill. It takes the treatments psychiatrists use for schizophrenia and gives them to your agent.
> L21: |imports `utils.net`, which has never existed|**Hallucination**|Tags every fact *Observed / Inferred / Assumed*. Ca
> L23: |forgets "never overwrite" after the chat gets summarised|**Memory loss**|Writes every rule into `CHART.md`. Re-rea

## 星数曲线

```mermaid
xychart-beta
    title "AhmadHassan-BTed/MyAgentIsSchizophrenic 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 1384 --> 1389
    line [1388, 1386, 1385, 1385]
```

2026-12-19 1,388 → 2027-01-02 1,385（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e815198f8f1c` · [字段定义](../../DATASET.md)*
