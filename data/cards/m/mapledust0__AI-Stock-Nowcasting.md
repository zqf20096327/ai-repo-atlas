# mapledust0/AI-Stock-Nowcasting

⭐ 45 · HTML · MIT · 推送 2026-11-21 · [GitHub](https://github.com/mapledust0/AI-Stock-Nowcasting) · 个人维护

**北大光华的实时股票截面预测研究项目与论文**

北京大学光华管理学院的研究项目，每日向具备联网搜索能力的前沿大语言模型提交固定十部分提示词，由模型自行检索公开信息并对 Russell 1000 成分股输出 [-5,+5] 吸引力评分；对 2025 年 4 月至 2026 年 11 月共 394 个交易日打分进行冻结存档并构建前 20 名价值加权组合，以工作论文（SSRN）、交互式收益图（plot.html/data.json）、图表与 LaTeX 表格形式发布。原始逐股评分与持仓不公开，结果仅声明用于学术与教育目的。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日以固定十部分提示词驱动前沿 LLM 联网生成股票评分
- 评分与报告在采集时冻结存档，不可回溯重估
- 发布工作论文 PDF、交互式收益序列（Top 10–200）与图表表格
- 跨 6 个预测期限（1 天至 2 年）的 [-5,+5] 信号

## 适用场景

- 查阅实时 agentic AI 选股预测的研究论文与结果
- 复现或检验 LLM 联网选股的收益序列数据
- 教学场景讨论 LLM 用于金融预测的方法论

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: View Paper PDF
> L60: This public repository shares the latest manuscript, interactive return series, and published figures and summary t

## 星数曲线

```mermaid
xychart-beta
    title "mapledust0/AI-Stock-Nowcasting 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-12-01"]
    y-axis "stars" 40 --> 46
    line [41, 42, 41, 43, 44, 45, 45]
```

2026-10-29 41 → 2026-12-01 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `db2c8e154b95` · [字段定义](../../DATASET.md)*
