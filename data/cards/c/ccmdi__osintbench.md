# ccmdi/osintbench

⭐ 15 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ccmdi/osintbench) · [官网](https://osintbench.org) · 个人维护

**评测 LLM OSINT 能力的基准：定位/识别/时序/分析**

面向语言模型的 OSINT 任务基准框架，任务分四类：地理定位、信息识别、时间推理与一般分析。用户需自行构建数据集（metadata.json 加可选图片），通过 uv 运行 vf-run 对指定模型跑评测，支持 openai/anthropic/gemini/xai/openrouter 配置档；评分含距离阈值与 LLM judge 判分，可生成 Markdown 报告（pass@k、成本、耗时）与 Streamlit 查看器。判定要求 judge 与被测模型不同家族，并支持人工标注校准 judge 一致性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类 OSINT 任务：定位（500 m 通过阈值）、识别、时序、分析
- 多 provider 配置档与 LLM judge 评分，要求跨家族 judge
- 工具缓存与 replay 模式保证试验可复现、可离线
- 报告含 pass^k/pass@k、token 成本折算与 Streamlit 运行浏览器

## 适用场景

- 评估模型在图像定位等开源情报任务上的表现
- 用 pass@k 与成本折算对比多个模型的评测结果
- 校准 LLM judge 与人工标注的一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: OSINTbench is a benchmark for evaluating how well large language models can perform open-source intelligence (OSINT)
> L41: Pick a provider profile from `configs/` and pass the model id with `-m`:

## 星数曲线

```mermaid
xychart-beta
    title "ccmdi/osintbench 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `edd20ae298c9` · [字段定义](../../DATASET.md)*
