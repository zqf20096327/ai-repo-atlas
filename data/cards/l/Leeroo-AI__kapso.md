# Leeroo-AI/kapso

⭐ 232 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Leeroo-AI/kapso) · [官网](https://docs.leeroo.com/docs) · 组织维护 · 中文 README

**面向 ML/算法目标的自主实验引擎：跑实验、部署最优解并沉淀经验**

以 Python 包（PyPI: leeroo-kapso）形式提供的实验引擎：给定目标与成功标准后，在领域 harness 中运行假设驱动的实验树并逐一验证，将最优解适配部署到目标栈，再从每次运行中归纳带 credence 分数与适用边界的经验库。经验库建在 git 上，可分享与更新；推理通过编码代理 CLI（Claude Code/Codex）执行，无直接 API 回退；模型与代理均可通过配置替换。预算可按迭代数、时间与美元成本约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 假设驱动的实验树搜索，由带指纹的独立评估器验证结果
- 经验库（bank of lessons）带 credence 分数与适用边界，基于 git 分享/更新
- 支持 Docker/Modal/BentoCloud/LangGraph Platform 多种部署目标
- 模型无关、编码代理无关，全部模型名集中在单一配置文件

## 适用场景

- 让引擎自主跑 MLE-Bench/RelBench 类 ML 竞赛与建模任务
- 把实验得到的最优方案自动适配部署到本地或云端运行时
- 在团队内积累可复用、可度量改进的领域实验经验库

## 场景标签

`编码 Agent` `模型训练` · 领域:编码与开发

## 证据(README 行号)

> L47: Kapso is an open-source engine that runs experiments, deploys the best solution, and learns from every run. It star
> L53: Over time the domain harness carries a bank of lessons: the experimented best practices of that environment. Kapso 
> L84: **1. Prerequisites.** Kapso runs its inference through coding-agent CLIs

## 星数曲线

```mermaid
xychart-beta
    title "Leeroo-AI/kapso 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 122 --> 243
    line [134, 136, 132, 139, 153, 213, 218, 222, 227, 229, 230, 231, 233, 231, 232, 232]
```

2026-10-28 134 → 2026-12-25 232（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8712ec592d4f` · [字段定义](../../DATASET.md)*
