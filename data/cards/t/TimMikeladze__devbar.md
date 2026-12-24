# TimMikeladze/devbar

⭐ 33 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TimMikeladze/devbar) · [官网](https://devbar.sh) · 个人维护

**给开发者用的网页标注工具栏，将 UI 批注导出为 agent 可用提示词**

以 React 组件、CDN 脚本与 Chrome 扩展三种形态嵌入任意网站的工具栏：提供 Select（选择器、React 组件树、诊断信息）、Marker、Draw、截图与录屏等标注工具，所有采集结果汇入 Annotations 面板并连同任务描述导出为单一提示词。通过本地 CLI（devbar init/start/mcp）向 claude、codex、opencode 等 agent CLI 分发报告，或经内置 MCP 服务器供已有 agent 会话拉取，Agent 面板展示运行状态、模型、耗时与费用。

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

- 五种标注工具：元素选择（选择器+React 组件路径）、图钉、手绘、区域截图、标签页录屏
- 一键导出包含选择器、样式、截图与任务描述的 agent-ready 提示词
- Push/Pull 两种报告通路：分发给本地 agent CLI 或经 MCP 供已有会话拉取
- 自实现 MCP 服务器（不依赖 MCP SDK），仅 react/react-dom 等少量依赖

## 适用场景

- 在设计评审中标注页面问题并生成给编码 agent 的修复任务
- 把 UI bug 报告连同选择器与截图直接派发给本地 agent CLI
- 通过 Chrome 扩展在任意第三方网站上采集元素信息交给 agent

## 场景标签

 · 领域:开发者工具/前端工作流

## 证据(README 行号)

> L97: - **Push** — the report is handed to an agent CLI (`claude`, `codex`, or
> L111: |`devbar mcp`|MCP server on stdio|
> L105: claude mcp add devbar -- bunx devbar.sh mcp

## 星数曲线

```mermaid
xychart-beta
    title "TimMikeladze/devbar 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-25 33 → 2026-12-24 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c75d3cced0b` · [字段定义](../../DATASET.md)*
