# facebookresearch/meta-agents-research-environments

⭐ 606 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/facebookresearch/meta-agents-research-environments) · [官网](https://facebookresearch.github.io/meta-agents-research-environments/) · 组织维护

**供研究者在动态场景中评测 AI agent 的平台**

Meta 开源的 agent 评测平台：在随时间演化、含动态事件的环境中运行多步推理任务，内置 Gaia2 基准（800 个场景、10 个 universe、10+ 步任务），支持自定义场景与交互式 GUI 监控。通过 uvx 或 pip 安装，模型接入经 LiteLLM 配置，另提供多语言扩展 Omnilingual-Gaia2 与链式 Sequential 运行模式。MIT 许可，附论文与自发布排行榜。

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

- Gaia2 基准：800 个动态场景、跨 10 个 universe 的 agent 能力评测
- 动态演化环境：事件驱动、任务随新信息变化
- Web GUI 支持场景探索与实时 agent 监控、DAG 可视化
- 多语言扩展 Omnilingual-Gaia2 覆盖 10 种语言

## 适用场景

- 在动态多步任务上评估自研 agent 的表现
- 为 agent 评测构建自定义场景与验证逻辑
- 多语言环境下评测 agent 并提交排行榜结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Meta Agents Research Environments (ARE) is a platform designed to evaluate AI agents in dynamic, realistic scenarios
> L119: ARE supports multiple AI model providers through LiteLLM:

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/meta-agents-research-environments 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 580 --> 608
    line [582, 585, 587, 586, 588, 590, 593, 594, 596, 597, 599, 598, 600, 601, 603, 604, 605, 606]
```

2026-12-01 582 → 2026-12-30 606（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bfa615133aea` · [字段定义](../../DATASET.md)*
