# lymvista/DeskDive

⭐ 4,955 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://lymvista.github.io/DeskDive/) · 个人维护

**开源桌面控制工具：让 AI 模型低延迟观察和操作电脑**

以 Rust 编写的单二进制桌面控制工具，为 AI 模型或编码代理提供屏幕捕获、指针/键盘控制与穿透悬浮层。核心机制包括：单一写入常驻守护进程、5 角色推理路由（Speech/Brain/Decide/Motor/Verify）、四套桌面后端（X11/Wayland/macOS/Windows）。安全方面提供物理输入立即暂停、双击 Escape 停止、本地 Confirm 确认门（MCP 调用方无法绕过）与 HUD 帧排除。支持独立 TUI、MCP 服务器、CLI 及本地 ACP 上行；无需 CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 角色推理路由，仅 Brain 必需，默认 motor/verify 零 CUDA
- 本地 Confirm 确认门，MCP 调用方无法批准或绕过
- 物理鼠标/键盘输入立即暂停自动化并释放按住的输入
- 19 个 --json CLI 命令、6 个 MCP 工具、5 种本地 ACP 上行

## 适用场景

- 让 Claude Code、Codex、Cursor 等编码代理直接操作桌面 GUI
- 通过 TUI 用语音或文本发起带确认门的桌面自动化会话
- 在无 API key 情况下用 Ollama 本地模型巡检机器

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: DeskDive gives any AI model (or existing coding agent) low-latency screen observation, pointer/keyboard control, an
> L75: |**Coding agent MCP**|`deskdive connect claude-code` Also: `codex`, `opencode`, `cursor`|Registers `deskdive mcp` w
> L84: DeskDive is split into four layers: entry points (`ui`, `cli`, `mcp`, `uplink`, native HUD/tray), a single-writer r

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 5436
    line [140, 2104, 3115, 3893, 4400, 4955]
```

2026-12-17 140 → 2026-12-22 4,955（+4,815）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e8748de73cd3` · [字段定义](../../DATASET.md)*
