# omarjmh/afterlight

⭐ 9 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/omarjmh/afterlight) · 个人维护

**把 AI agent 的工具调用渲染为可交互答案的场景引擎**

Afterlight 将一次小体量 JSON 工具调用转换为交互式答案：模型只需描述一次场景，本地渲染器负责绘制并处理拖拽、滑块等交互，交互过程不产生额外模型调用与 token 消耗。内置野火、星空、单摆/函数图像等场景渲染器，可通过 Pi Roam 插件、Vercel TUI 终端查看器、MCP stdio 服务器、便携 skill 等多种宿主集成，并支持导出可离线打开的交互 HTML 页。README 标注为 developer preview，模型可能跳过卡片或给出错误公式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型一次描述场景，本地渲染器处理全部交互，零额外模型调用
- 沙箱化算术表达式解析器构建表达式树，不使用 eval
- 支持 Pi Roam 插件、TUI 终端、MCP 客户端、便携 skill 多宿主接入
- Save answer 可导出单个交互式离线 HTML 页，离线画廊含 21 个示例

## 适用场景

- 在 Pi Roam 对话中让模型生成可拖拽交互的野火/星空演示
- 在终端用 TUI 查看器探索单摆周期等函数图像
- 给本地 MCP 客户端接入交互式答案卡片
- 导出可离线分享的交互式说明页面

## 场景标签

 · 领域:开发者工具/Agent 生态

## 证据(README 行号)

> L5: Afterlight turns a small JSON tool call into an interactive answer. The model describes the scene once. A local rend
> L43: |Generate interactive HTML in Codex, Claude Code, Pi or OpenCode|Download the portable skill and choose a skills di
> L69: Agents use their configured providers, including local models such as Qwen. Afterlight validates each scene before 

## 星数曲线

```mermaid
xychart-beta
    title "omarjmh/afterlight 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 10
    line [3, 6, 8, 9, 9]
```

2026-12-24 3 → 2026-12-30 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5d97f74ce75a` · [字段定义](../../DATASET.md)*
