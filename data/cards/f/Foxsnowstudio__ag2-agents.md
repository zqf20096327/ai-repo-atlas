# Foxsnowstudio/ag2-agents

⭐ 431 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Foxsnowstudio/ag2-agents) · [官网](https://foxsnowstudio.github.io/ag2-agents/) · 个人维护

**面向开发者的 Windows 多智能体编排框架，把对话与工具调用组成可运行工作流**

面向在小型软件团队构建内部工具的后端工程师，围绕多智能体编排提供参考文档与工作流机制：GroupChat 管理器中配置 planner/worker 角色的消息路由与终止条件；agent 配置编辑器定义 system message 与工具列表；工作流画布绘制会话图，运行时提供 trace 逐步调试、工具调用日志与从指定轮次重放的 replay；产物可导出为可运行 bundle 与 JSON 会话规格，CLI runner 可在 CI 中执行同一 bundle。README 声明该框架名称仅作描述用途，具体行为取决于所运行版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GroupChat 消息路由与终止条件配置
- run trace 逐轮调试与工具调用日志检查
- replay 从指定轮次重跑而无需重开整个会话
- 导出可运行 bundle 与 JSON 会话规格，CLI 在 CI 执行

## 适用场景

- 让多个 agent 分工完成调研、数据拉取与报告撰写
- 调试多智能体会话中错乱的对话流程
- 把多智能体工作流接入 CI 防止行为漂移

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Ag2 Agents - Multi-Agent Orchestration Framework on Windows 10/11
> L25: Most mornings I'm in the GroupChat manager, wiring a planner agent to two worker agents and watching the transcript
> L59: Ag2 Agents is a framework name used here for descriptive purposes. Agent orchestration behavior, available tools, a

## 星数曲线

```mermaid
xychart-beta
    title "Foxsnowstudio/ag2-agents 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 469
    line [47, 175, 258, 363, 431, 431]
```

2026-12-24 47 → 2026-12-29 431（+384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `bc0774e56694` · [字段定义](../../DATASET.md)*
