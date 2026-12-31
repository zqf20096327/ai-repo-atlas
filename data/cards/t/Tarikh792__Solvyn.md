# Tarikh792/Solvyn

⭐ 3 · Python · 推送 2026-11-20 · [GitHub](https://github.com/Tarikh792/Solvyn) · 个人维护

**给开发者的 LLM 评测工作台：运行、检查并对比模型回答**

基于 Python + Streamlit 的本地评测应用：将 CSV 问答数据集提交给 Groq 托管的模型，计算 Exact Match、Token F1、关键词覆盖与 all-MiniLM-L6-v2 语义相似度等指标，用 Plotly 可视化延迟与 token 消耗，评测历史存于本地 SQLite 并支持两次实验对比。每数据集上限 100 条用例；README 明确指出指标不验证事实正确性，定位为评测工作台而非幻觉检测器；开发版本面向本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种评测指标：精确匹配、Token F1、关键词覆盖、嵌入语义相似度
- CSV 数据集上传、编辑与校验，单数据集上限 100 条用例
- SQLite 保存运行历史并支持两次实验的差异对比
- Plotly 可视化指标、响应延迟与 token 消耗，结果导出 CSV

## 适用场景

- 对 Groq 托管模型跑可重复的问答评测
- 对比两次评测实验的分数与执行统计
- 导出评测报告用于记录模型质量表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: SOLVYN is a Python-based evaluation application that helps developers run repeatable LLM tests, inspect model output
> L11: - **LLM Evaluation:** Execute question-and-answer datasets against a Groq-hosted language model.
> L120: SOLVYN is intended as a practical evaluation workbench, not a certified hallucination detector.

## 星数曲线

```mermaid
xychart-beta
    title "Tarikh792/Solvyn 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6562293528e0` · [字段定义](../../DATASET.md)*
