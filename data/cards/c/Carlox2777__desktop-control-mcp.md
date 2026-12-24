# Carlox2777/desktop-control-mcp

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Carlox2777/desktop-control-mcp) · 个人维护

**Windows 桌面控制 MCP 服务器：让 AI agent 操控鼠标键盘与屏幕**

一个基于 Python 的 MCP 服务器，向 AI 客户端（Antigravity、Claude Code、Codex、Cursor 等）提供 16 个桌面控制工具：截屏（含 0–1000 坐标网格）、鼠标点击/拖动/滚动、键盘输入/粘贴/快捷键、窗口列表与聚焦等。设计上通过 JPEG 压缩、动作后立即回传截图、组合动作（如 click_and_paste）减少截图往返。仅支持 Windows，需 Python 3.10+，从源码克隆安装，MIT 许可。模型由接入的 AI 客户端提供，本服务器不内置模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个桌面控制工具：截屏、鼠标、键盘、快捷键、窗口管理
- 组合动作与 screenshot_after 参数减少截图往返次数
- 安全机制：FAILSAFE 角停与 dry-run 模式
- 支持语音模式下口头下达指令

## 适用场景

- 让 AI agent 代为操作 Windows 上的应用完成重复性任务
- 通过对话或语音指示 agent 打开并操作程序
- 自动化 Windows 文件选择对话框中的文件选取

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Let any AI agent **control your Windows mouse, keyboard, and see your screen** via the **Model Context Protocol (MCP
> L55: - Windows (uses `pygetwindow` for window management)
> L58: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Carlox2777/desktop-control-mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f769fecc0cf` · [字段定义](../../DATASET.md)*
