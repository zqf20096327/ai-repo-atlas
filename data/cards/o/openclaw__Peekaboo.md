# openclaw/Peekaboo

⭐ 5,662 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](https://peekaboo.sh) · 个人维护

**macOS 屏幕捕获与 UI 自动化 CLI，可接入 MCP 客户端**

提供 macOS 下的截屏、无障碍 UI 检查与原生 UI 自动化工具集，包含 CLI 与菜单栏应用两种形态。用户可直接执行 see/click/type 等命令，也可让内置 agent 规划多步操作（需配置模型提供者），或通过 MCP server 将同一工具集暴露给 Claude Code、Cursor 等 MCP 客户端。要求 macOS 15+，HTTP 传输默认关闭并需令牌鉴权。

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

- 截屏+结构化 UI 元素映射（see 命令输出带元素 ID 的 JSON）
- 内置 agent 支持自然语言多步自动化（需配置模型提供者）
- MCP server 可被多个客户端共享，stdio 默认、HTTP 可选且仅本机监听
- Homebrew/npm/DMG 三种安装途径

## 适用场景

- 让 AI agent 在 Mac 上完成截屏观察并点击/输入的桌面操作
- 通过 MCP 在 Claude Code 或 Cursor 中调用 Mac 自动化工具
- 编写脚本批量操作 macOS 应用窗口与菜单

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L87: Agent runs need a configured model provider. See agent setup for providers and sessions, or MCP setup to expose Pee

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5507 --> 5676
    line [5521, 5536, 5541, 5555, 5556, 5559, 5561, 5569, 5575, 5576, 5578, 5584, 5594, 5599, 5604, 5607, 5610, 5620, 5627, 5637, 5644, 5645, 5654, 5657, 5662]
```

2026-11-25 5,521 → 2026-12-24 5,662（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `90811baa814e` · [字段定义](../../DATASET.md)*
