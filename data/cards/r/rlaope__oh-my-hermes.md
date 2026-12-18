# rlaope/oh-my-hermes

⭐ 6,773 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护 · 中文 README

**为 Hermes Agent 提供多通道并行技能与模型路由的操作层**

oh-my-hermes 是构建在 Hermes Agent 之上的插件/技能操作层，不修改或替换 Hermes 本体。它按工作类别（ultrabrain、deep、visual-engineering 等）为每条并行通道分配模型链与推理强度，模型被拒绝时自动切换到链中下一个；/dag-ulw 将目标拆成并行节点图并由独立节点验证；内置百余个 omh-* 专家技能由路由器按需加载。提供 omh local-setup 检测本地运行时并生成 local-only/hybrid 预设，附带 omher 桌面应用与多渠道安装（curl/brew/npm/bun/Hermes skill tap）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按类别分配模型链与推理强度，拒绝时自动切换下一模型
- /dag-ulw 目标拆为并行节点图，独立节点验证后才报告完成
- 百余个 omh-* 专家技能由路由器按需加载为工具调用
- omh local-setup 检测 Ollama/llama.cpp/LM Studio/vLLM/MLX 并生成本地预设

## 适用场景

- 让多个 agent 通道并行处理同一目标的子任务
- 在本地模型上运行经过调优的工作流预设
- 为不同工作类别指定并切换模型与推理强度
- 在桌面应用中集中管理 Hermes bot 与编码 CLI

## 场景标签

`模型网关` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L17: You keep talking to Hermes. OMH puts a coworker with its own skill and model on each lane, in parallel.
> L94: > Hermes Agent by Nous Research The self-improving agent OMH runs on — independent plugin and skill layer with zero

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5662 --> 6865
    line [5762, 5786, 5819, 5850, 5938, 5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765]
```

2026-11-19 5,762 → 2026-12-18 6,765（+1,003）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b481d4af0517` · [字段定义](../../DATASET.md)*
