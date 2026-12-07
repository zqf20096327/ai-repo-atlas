# AlfredQianQian/Business-Investment-Intelligence

⭐ 10 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/AlfredQianQian/Business-Investment-Intelligence) · [官网](https://alfredqianqian.github.io/Business-Investment-Intelligence/) · 个人维护 · 中文 README

**面向投资分析者的上市公司尽调与估值 AI agent 技能**

一个方法论驱动的 AI agent 技能，覆盖行业研究、商业模式评估、财务尽调、盈利质量与估值四个维度，通过 Skills CLI 安装到 Claude Code 等 agent 中，指导 agent 按证据标准输出 Finding/Evidence/Analysis 结构化结论。附两个本地脚本可将 JSON 规格生成 .docx 报告与 PNG 图表，含三个公开公司案例、文档站与 Zenodo DOI 存档。它不抓取数据、不自动建模或计算估值，数字须由用户提供；仅限研究与内部决策用途，非投资/法律/审计建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 深度分级路由：完整尽调、轻量行业扫描或定向科目审查只运行所需模块
- 证据驱动输出：每条发现按 Finding/Evidence/Analysis/Risk Level/Impact/Recommendation 结构
- 禁止循环估值：WACC、永续增长与现金流独立估计，禁止反向求解 WACC 匹配预设 EV
- 按业务模式（SaaS/制造/制药/平台/保险经纪）选择行业指标集

## 适用场景

- 用 AI agent 对上市公司公开材料执行商业与财务尽调
- 从财报检验盈利质量并桥接报告 EBITDA 与可持续 EBITDA
- 构建非循环的 DCF 估值框架并撰写可溯源的投资备忘录

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: Business & Investment Intelligence is an open-source AI agent skill for business analysis, industry research, inves
> L32: This is a **methodology-driven AI agent skill plus two local report/chart generators**. It instructs an agent how t
> L66: **Status:** ten core methodology articles plus two support pages are published. Each has definitions, reasoning, wo

## 星数曲线

```mermaid
xychart-beta
    title "AlfredQianQian/Business-Investment-Intelligence 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c059a31dc3c4` · [字段定义](../../DATASET.md)*
