# rlaope/oh-my-hermes

⭐ 6,420 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护

**给 Hermes Agent 加并行 AI 同事与模型路由的运行层**

oh-my-hermes 是架在 Hermes Agent 之上的操作层：将用户目标拆成小节点图并行执行，每个工作道按类别（ultrabrain、deep、quick 等）路由到对应模型链与推理力度，provider 拒绝模型时沿链下移；内置百余个 omh-* 专家技能由路由按需加载，提供 LSP 工具、带书面理由的记忆审查、以测试/评审/CI 通过为准的完成判定；另提供基于 Tauri 的桌面应用聚合 Hermes 机器人与编码会话。通过 curl/brew/npm/bun 安装，需先有 Hermes Agent。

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

- 目标拆为节点图并行执行，节点间不共享写作用域，失败节点先修复再报告
- 按工作类别路由模型链，provider 拒绝时自动下移，omh model 可查看与编辑
- 百余个 omh-* 专家技能由路由按需加载为工具调用
- 以测试/评审/CI 门实际通过作为 verified 判定，区分 reported done 与 verified

## 适用场景

- 把一个大目标交给多个并行工作道分头完成并自动验证
- 为不同类型任务（深度推理、快速修改、前端工程）配置不同模型与力度
- 在一个桌面窗口里管理多个 Hermes 机器人与编码 agent 会话

## 场景标签

`模型网关` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L87: > Hermes Agent by Nous Research The agent OMH runs on. OMH is an independent, unofficial layer on top.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `73ee3bff60e7` · [字段定义](../../DATASET.md)*
