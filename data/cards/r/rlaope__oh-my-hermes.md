# rlaope/oh-my-hermes

⭐ 6,487 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护

**为 Hermes Agent 提供多模型并行协作与任务图编排的运行层**

oh-my-hermes 是构建在 Hermes Agent 之上的操作层，不替换 Hermes 本体。它按工作类别（ultrabrain、deep、visual-engineering、quick 等）为每条并行 lane 选择模型链与推理强度，provider 拒绝时自动切换到链中下一模型；`/dag-ulw` 将目标拆成可并行执行的小节点图，并由独立节点验证目标、修复失败节点。附带百余个 `omh-*` 专家技能按需路由加载、可选 LSP 工具、带审计的长期记忆机制，以及集成 bots 与编码 agent 的 Tauri 桌面应用。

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

- 按工作类别路由模型链与推理强度，provider 拒绝时链式回退
- `/dag-ulw` 将目标转为并行节点图并独立验证目标
- 百余个 omh-* 专家技能由路由按需加载为工具调用
- 提供 macOS/Linux/Windows 桌面应用与 OMH TUI

## 适用场景

- 在 Hermes Agent 中并行执行拆解后的编码任务
- 为不同工作类别配置并校准各模型家族的提示
- 用 ulw-work/ulw-loop 等工作流驱动计划-构建-验证循环

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L17: You keep talking to Hermes. OMH puts a coworker with its own skill and model on each lane, in parallel.
> L270: Hermes Agent already runs the loop. OMH decides what goes into it: which

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5125 --> 6537
    line [5242, 5366, 5475, 5557, 5634, 5672, 5702, 5724, 5746, 5762, 5786, 5819, 5850, 5938, 5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6420]
```

2026-11-08 5,242 → 2026-12-08 6,420（+1,178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dce4feea5859` · [字段定义](../../DATASET.md)*
