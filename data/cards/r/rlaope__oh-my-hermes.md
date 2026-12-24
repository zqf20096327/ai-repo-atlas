# rlaope/oh-my-hermes

⭐ 6,856 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护

**为 Hermes Agent 提供多模型并行编码工作流的操作层**

oh-my-hermes（OMH）是 Hermes Agent 之上的插件与技能层，不修补或替换 Hermes 本体。它按工作类别（ultrabrain、deep、visual-engineering、quick 等）为每条并行任务通道分配模型链与推理力度，provider 拒绝模型时自动切换下一个。提供多 Agent 并行、DAG 依赖图执行、Persistent 持续目标推进三类工作流，含长期记忆审查机制、LSP 工具（默认关闭）与百余个按需加载的 omh-* 专家技能。对本地模型运行时做检测并给出 local-only/hybrid-saver 预设。提供 CLI（omh）与 omher 桌面应用，状态须经验证门才算完成。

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

- 按工作类别为每条并行通道分配可编辑的模型链，失败自动切换下一模型
- Agents/DAG/Persistent 三类多 Agent 编排工作流
- omh local-setup 检测本地运行时并生成 local-only/hybrid-saver 预设
- omh-* 专家技能由路由按需加载，含验证门与证据状态

## 适用场景

- 在 Hermes Agent 上并行拆分编码任务给多个 Agent 并跟踪进度
- 本地模型环境下搭建 hybrid 预设的编码工作流
- 把一个目标拆成依赖图分步执行并验证结果

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L96: > Hermes Agent by Nous Research The self-improving agent OMH runs on — independent plugin and skill layer with zero

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5901 --> 6939
    line [5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665, 6701, 6713, 6765, 6773, 6787, 6818, 6838, 6841, 6853]
```

2026-11-25 5,987 → 2026-12-24 6,853（+866）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `88ca036869d2` · [字段定义](../../DATASET.md)*
