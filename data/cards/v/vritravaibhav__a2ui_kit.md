# vritravaibhav/a2ui_kit

⭐ 4 · Dart · MIT · 推送 2026-12-10 · [GitHub](https://github.com/vritravaibhav/a2ui_kit) · [官网](https://pub.dev/packages/a2ui_kit) · 个人维护

**把 AI Agent 的 A2UI JSON 渲染为 Flutter 原生组件的 UI 库**

面向 Flutter 开发者的 Generative UI 库：Agent 发送 A2UI JSON，本库将其绘制为原生组件，覆盖布局、文本、LaTeX 数学、Markdown、表格、图表、表单、SVG、地图等类别。实现 CopilotKit A2UI Playground 目录（81 组件，69 个标准组件），组件名、props 与 JSON Schema 与 CopilotKit 一致，并按相同规则校验 Agent 操作、返回相同错误信息。依赖 a2ui_core 与 a2ui_flutter（A2UI 1.0），提供操作校验器、ID 规范化、用户输入数据保护、组件覆盖构建器与主题定制。地图与 favicon 依赖第三方服务。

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

- 实现 CopilotKit A2UI Playground 目录，81 组件（69 个标准组件可渲染）
- Agent 操作校验与 CopilotKit 一致，含错误信息回传
- 提供 ID 规范化、用户输入数据保护、组件覆盖构建器
- 图表按 TanStack Charts/recharts 定义移植绘制，支持屏幕阅读器

## 适用场景

- 为 Flutter 应用接入 AI Agent 的生成式界面
- 让为 CopilotKit playground 编写的 Agent 直接驱动 Flutter 应用
- 在移动端/桌面/网页渲染 Agent 返回的图表、表格与表单

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Generative UI for Flutter. Your AI agent sends A2UI
> L13: `a2ui_core` (A2UI 1.0), so an agent

## 星数曲线

```mermaid
xychart-beta
    title "vritravaibhav/a2ui_kit 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d530e89e283f` · [字段定义](../../DATASET.md)*
