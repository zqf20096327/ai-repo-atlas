# openclaw/Peekaboo

⭐ 5,654 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](http://www.peekaboo.boo) · 个人维护

**macOS 屏幕捕获与 UI 自动化 CLI，可暴露给 MCP 客户端**

Peekaboo 提供 macOS 命令行与菜单栏应用，功能覆盖屏幕截图、基于 Accessibility 的 UI 结构检查（输出带元素 ID 的结构化 UI 映射）、点击/输入/滚动等原生 UI 自动化，以及窗口、菜单、Dock 等系统控制。内置 agent 可将观察与动作工具组合为自然语言多步任务，也可通过 MCP server 把同一工具集暴露给 MCP 客户端；agent 运行需另行配置模型提供方。需 macOS 15+、屏幕录制与辅助功能权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕截图与结构化 UI 映射（不透明元素 ID）
- click/type/press/scroll/drag/set-value 等 UI 自动化命令
- 自然语言 agent 与可暴露给 MCP 客户端的工具集
- 支持 hosted、compatible、local 模型后端配置

## 适用场景

- 让 AI 客户端通过 MCP 控制与检查 macOS 应用界面
- 脚本化执行截图与 UI 自动化流程
- 用自然语言下达多步应用操作任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L87: Agent runs need a configured model provider. See agent setup for providers and sessions, or MCP setup to expose Pee

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 5497 --> 5668
    line [5511, 5521, 5536, 5541, 5555, 5556, 5559, 5561, 5569, 5575, 5576, 5578, 5584, 5594, 5599, 5604, 5607, 5610, 5620, 5627, 5637, 5644, 5645, 5654]
```

2026-11-23 5,511 → 2026-12-22 5,654（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ade1d992f817` · [字段定义](../../DATASET.md)*
