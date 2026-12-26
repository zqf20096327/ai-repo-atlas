# a2ui-project/a2ui

⭐ 20,450 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/a2ui-project/a2ui) · [官网](https://a2ui.org/) · 组织维护

**面向 agent 开发者的生成式 UI 框架与协议**

A2UI（Agent-to-User Interface）是一个开源生成式 UI 框架，由流式低延迟协议、多框架原生渲染器和多语言 agent SDK 组成。agent 以数据而非代码描述 UI，经 schema 校验后由宿主应用用原生组件渲染，覆盖 React、Angular、Lit、Flutter、SwiftUI 与 Jetpack Compose。通过能力边界与禁止可执行代码来约束 agent 可做的操作，支持远程 agent 与信任边界场景。以 PyPI、npm、pub、Swift Package Manager 发布各层包，另有 Composer 可视化编辑器与 Theater 演示，无需安装即可试用。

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

- UI 以数据表达并经 schema 校验，禁止任意可执行代码
- 提供 Python、TypeScript、Dart、Swift 的 agent SDK 与核心库
- 渲染器覆盖 React/Angular/Lit/Flutter/SwiftUI/Jetpack Compose
- 支持流式渐进渲染与可切换的推理格式

## 适用场景

- 让 agent 动态生成引导用户完成任务的界面流程
- 同一个 agent 向多平台流式输出一致的 UI
- 在不信任的远程 agent 与宿主应用之间建立数据安全边界
- 将 MCP 工具调用结果渲染为原生界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A2UI (Agent-to-User Interface) is an open-source generative UI framework,
> L7: low latency, native renderers for web and mobile frameworks, and agent SDKs
> L87: 1. **Inference**: An agent (typically backed by a language or a decision model)

## 星数曲线

```mermaid
xychart-beta
    title "a2ui-project/a2ui 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18619 --> 20616
    line [18785, 18896, 18975, 19039, 19116, 19192, 19265, 19330, 19382, 19423, 19503, 19618, 19665, 19692, 19708, 19730, 19792, 19814, 19868, 19902, 19932, 19960, 20006, 20026, 20187, 20375, 20450]
```

2026-11-27 18,785 → 2026-12-26 20,450（+1,665）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7561c8cba356` · [字段定义](../../DATASET.md)*
