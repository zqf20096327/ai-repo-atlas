# pgalko/BambooAI

⭐ 858 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/pgalko/BambooAI) · [官网](bambooai.org) · 个人维护

**面向数据工作者的可审计 AI 数据分析工作台**

AI 驱动的数据分析工作台：核心是一个在持久 Python 内核中工作的 LLM Analyst，接受数据集与问题后探索数据、写并执行代码、迭代得出分析；完整保留代码、输出、图表、中间结果与模型交互记录，数值结论关联到产生它的代码，分析完成后在全新内核中重放计算以验证可复现性。Adaptive 模式引入独立 Reviewer 模型审查证据；分析可转为可复用例程应用到新数据集。Python 代码在隔离 Docker 容器中执行，支持商业与本地开源权重模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整计算记录保留与全新内核重放验证，数值结论可溯源到代码
- Adaptive 模式的独立 Reviewer 模型可质疑假设并要求补充检验
- 支持商业与本地开源权重模型（Ollama/vLLM 本地推理）
- 完成的可转化为可复用例程，无需再次 LLM 调用即可应用到新数据

## 适用场景

- 上传 CSV/Parquet/JSON/XLSX 数据并用自然语言提问做分析
- 需要核验 AI 分析结论可复现性的数据科学工作
- 从重复测量数据（运动科学/生理数据）中溯源统计结果
- 将已有分析固化为例程批量应用到新数据集

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: BambooAI is an AI-powered data analysis workbench designed to make the analytical process transparent, reproducible 
> L11: At its core is an LLM Analyst working in a persistent Python environment. Given a dataset and a question, the Analy
> L69: The application supports a range of commercial and open-weight models, including locally hosted models served throu

## 星数曲线

```mermaid
xychart-beta
    title "pgalko/BambooAI 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 819 --> 861
    line [822, 842, 844, 845, 846, 847, 849, 848, 849, 850, 851, 853, 854, 855, 856, 857, 858, 858]
```

2026-11-06 822 → 2026-12-06 858（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e34cfd0ef829` · [字段定义](../../DATASET.md)*
