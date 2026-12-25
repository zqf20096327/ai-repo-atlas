# FibonaAI/llm-mini-bench

⭐ 5 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/FibonaAI/llm-mini-bench) · 个人维护

**低成本快速筛查 LLM 能力的 12 任务基准工作区**

面向模型的快速筛查型评测工作区：每个题库（2.0/1.0 两个版本）运行 12 个任务，覆盖知识、推理、代码语义、证据综合、指令遵循与工具使用六类；答案经固定工具 schema 以数据形式提交并评分，不执行模型代码，工具仅在本地模拟器中运行。可在 Magpie 内通过插件安装运行，也可用 Bun 独立启动服务；结果以分数对成本/token/耗时图表呈现，支持基线保存与样本重试。请求经由用户选择的上游账号，可能产生费用。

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

- 12 个任务分六类（知识/推理/代码语义/证据综合/指令遵循/工具使用）
- 2.0 与 1.0 题库可在顶部栏切换，图表与基线相互隔离
- 固定工具 schema 提交与数据化评分，工具仅在本地模拟器运行
- 支持按轮次（1/3 轮）评估一致性并手动重试失败样本

## 适用场景

- 快速对比多个模型或账号的总体能力与成本
- 检查 Thinking 设置对评测结果的影响
- 筛选模型后以基线保存结果跟踪后续变化

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **A quick, low-cost first look at a language model's capabilities.**
> L22: Built for quick screening rather than a leaderboard. All answers are submitted through a fixed tool schema and grad
> L54: Requires Bun 1.4.0 or later. Clone the repo and configure upstream routes, then start the service:

## 星数曲线

```mermaid
xychart-beta
    title "FibonaAI/llm-mini-bench 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-13 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0cebf07b4f8e` · [字段定义](../../DATASET.md)*
