# openclaw/Peekaboo

⭐ 5,645 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](http://www.peekaboo.boo) · 个人维护

**macOS 屏幕捕获与 UI 自动化 CLI/MCP 服务器，供 AI 代理调用**

Peekaboo 提供 macOS 屏幕截图、辅助功能检查与原生 UI 自动化的 CLI 与菜单栏应用，支持观察屏幕、选取界面元素并执行点击/输入等操作，可将同一工具集通过 MCP 暴露给客户端，或用内置 agent 以自然语言执行多步骤任务；agent 运行需配置模型提供商。CLI 与应用要求 macOS 15 及以上，可经 Homebrew、npm 或 GitHub Release DMG 安装，源码构建需 Swift 6.2 与 Node.js 22。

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

- CLI 支持屏幕捕获、结构化 UI 元素检查与点击/输入/滚动等自动化操作
- 内置 agent 以自然语言执行多步骤自动化任务，需配置模型提供商
- 可作为 MCP 服务器接入 Codex、Claude Code、Cursor 等客户端
- 支持后台语义输入与精确窗口定位（window-id）

## 适用场景

- 让 AI 代理截屏并读取应用界面后执行自动化操作
- 通过命令行批量检查与操控 macOS 应用的窗口、菜单和对话框
- 把屏幕观察与 UI 操作工具集成到自己的 MCP 客户端工作流中

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L85: Agent runs need a configured model provider. See agent setup for providers and sessions, or MCP setup to expose Pee

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5495 --> 5658
    line [5508, 5511, 5521, 5536, 5541, 5555, 5556, 5559, 5561, 5569, 5575, 5576, 5578, 5584, 5594, 5599, 5604, 5607, 5610, 5620, 5627, 5637, 5644, 5645, 5645]
```

2026-11-22 5,508 → 2026-12-21 5,645（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `fcc926b6ee79` · [字段定义](../../DATASET.md)*
