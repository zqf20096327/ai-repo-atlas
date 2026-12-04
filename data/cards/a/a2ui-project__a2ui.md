# a2ui-project/a2ui

⭐ 19,265 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/a2ui-project/a2ui) · [官网](https://a2ui.org/) · 组织维护

**为 agent 应用提供的生成式 UI 框架与协议**

A2UI（Agent-to-User Interface）是开源生成式 UI 框架，包含面向低延迟流式动态界面的协议、Web 与移动端原生渲染器，以及多语言的 Agent SDK。Agent 以数据（受 schema 约束，而非可执行代码）描述界面，由核心库、框架适配器与组件目录组合成原生控件渲染到 React、Angular、Lit、Flutter、SwiftUI、Jetpack Compose 等框架。强调安全边界（禁止任意代码）、模型友好与流式渐进渲染、跨平台一致性。提供 Python/TypeScript/Dart/Swift 包发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以数据表达 UI 并经 schema 校验，禁止任意可执行代码
- 渲染器覆盖 React、Angular、Lit、Flutter、SwiftUI、Jetpack Compose
- 支持流式渐进渲染与可替换推理格式
- 含 MCP 目录包（调用 MCP 工具并渲染返回的 A2UI 消息）

## 适用场景

- 让 agent 以原生控件而非纯文本与用户交互
- 同一 agent 向多平台/多框架流式输出一致的 UI
- 跨信任边界的第三方 agent 需限制其能力范围
- 远程/服务端驱动并动态组合界面流程的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A2UI (Agent-to-User Interface) is an open-source generative UI framework,
> L87: 1. **Inference**: An agent (typically backed by a language or a decision model)
> L91: 2. **Transport**: An A2UI Agent SDK, embedded in a larger agent architecture,

## 星数曲线

```mermaid
xychart-beta
    title "a2ui-project/a2ui 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 16789 --> 19490
    line [17014, 17045, 17068, 17200, 17304, 17351, 17427, 17496, 17558, 17613, 17653, 17694, 17729, 18094, 18379, 18652, 18785, 18896, 18975, 19039, 19116, 19192, 19265]
```

2026-11-08 17,014 → 2026-12-04 19,265（+2,251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4481eb24ff44` · [字段定义](../../DATASET.md)*
