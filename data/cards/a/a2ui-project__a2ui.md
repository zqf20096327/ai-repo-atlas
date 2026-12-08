# a2ui-project/a2ui

⭐ 19,423 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/a2ui-project/a2ui) · [官网](https://a2ui.org/) · 组织维护

**生成式 UI 框架：agent 流式输出 UI 数据，应用用原生组件渲染**

A2UI（Agent-to-User Interface）是开源生成式 UI 框架，包含低延迟流式 UI 协议、面向 React/Angular/Lit/Flutter/SwiftUI/Jetpack Compose 的原生渲染器，以及多语言 Agent SDK。架构分推理、传输、渲染三层：agent 用 SDK 生成 UI 数据描述，SDK 解析校验并转为传输协议消息，渲染器将消息映射为原生组件。UI 以数据而非可执行代码表达，通过 schema 校验约束 agent 能力边界，支持跨信任边界使用。以 PyPI/npm/pub/Swift Package Manager 多端包发布。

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

- UI 以 schema 校验的数据表达，不含可执行代码，支持跨信任边界
- 多层渲染器：React、Angular、Lit、Flutter、SwiftUI、Jetpack Compose
- Python/TypeScript/Dart/Swift 多语言 Agent SDK
- A2UI Composer 可视化编辑器与 Theater 示例场景，无需安装即可试用

## 适用场景

- 让 agent 动态生成引导用户完成任务的界面流程
- 同一 agent 向多平台流式输出一致的 UI
- 在应用与第三方 agent 之间建立数据能力边界

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A2UI (Agent-to-User Interface) is an open-source generative UI framework,
> L34: business requirements of your application. A _core library_, a _native
> L91: 2. **Transport**: An A2UI Agent SDK, embedded in a larger agent architecture,

## 星数曲线

```mermaid
xychart-beta
    title "a2ui-project/a2ui 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16774 --> 19663
    line [17014, 17045, 17068, 17200, 17304, 17351, 17427, 17496, 17558, 17613, 17653, 17694, 17729, 18094, 18379, 18652, 18785, 18896, 18975, 19039, 19116, 19192, 19265, 19330, 19382, 19423, 19423]
```

2026-11-08 17,014 → 2026-12-08 19,423（+2,409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `806d8fad7179` · [字段定义](../../DATASET.md)*
