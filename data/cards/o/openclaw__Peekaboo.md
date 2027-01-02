# openclaw/Peekaboo

⭐ 5,701 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](https://peekaboo.sh) · 个人维护

**macOS 屏幕捕获与 UI 自动化 CLI，可经 MCP 供 AI agent 调用**

面向 macOS 的 CLI 与菜单栏应用：捕获屏幕截图、经 Accessibility 检查界面结构并输出带元素 ID 的 UI 映射，再执行点击、输入、窗口/菜单控制等后台自动化操作。内置 agent 可将观察与动作组合为自然语言多步任务，也可作为 MCP server 将同一工具集暴露给 MCP 客户端；agent 运行需配置模型提供方。要求 macOS 15+，提供 Homebrew、npm 与 DMG 安装途径。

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

- 屏幕捕获与 Accessibility 检查，输出带元素 ID 的结构化 UI 映射
- 点击、输入、窗口/菜单等 UI 自动化，支持后台投递
- 可选 MCP server，多个 MCP 客户端可共享一个进程
- 内置 agent 以自然语言执行多步桌面任务

## 适用场景

- 让 AI agent 感知屏幕并自动操作 macOS 应用
- 编写脚本自动化桌面应用的界面操作
- 为 MCP 客户端接入屏幕捕获与 UI 控制工具

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L95: Agent runs need a configured model provider. See agent setup for providers and sessions, or MCP setup to expose Pee
> L97: Several MCP clients can share one Peekaboo process on this Mac. Stdio remains the default. To opt into Streamable H

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5556 --> 5714
    line [5569, 5575, 5576, 5578, 5584, 5594, 5599, 5604, 5607, 5610, 5620, 5627, 5637, 5644, 5645, 5654, 5657, 5662, 5669, 5676, 5679, 5683, 5693, 5697, 5701, 5701]
```

2026-12-04 5,569 → 2027-01-02 5,701（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd1fd8c23222` · [字段定义](../../DATASET.md)*
