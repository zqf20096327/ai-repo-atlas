# lymvista/DeskDive

⭐ 4,400 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://lymvista.github.io/DeskDive/) · 个人维护 · 中文 README

**给 AI 模型与编码 Agent 提供低延迟桌面控制的开源 Rust 工具**

以单个约 14–18 MB 二进制运行于 Linux/macOS/Windows，为 AI 模型或既有编码 Agent 提供 X11/Wayland/macOS/Windows 四种桌面后端的屏幕观察、指针键盘控制与穿透 HUD，无需 Electron 外壳。四层架构含常驻守护进程与 5 角色推理路由（仅 Brain 必需，默认 motor/verify 零 CUDA）。安全机制包括物理输入即暂停、双击 Escape 即停、本地 Confirm 门（MCP 调用方无法代批）。支持独立 TUI、18 条 CLI 命令、MCP 注册与本地 ACP 上行，覆盖语音或文本会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制约 14–18 MB，覆盖 Linux X11/Wayland、macOS、Windows
- MCP 模式提供 6 个工具（desktop_observe/desktop_act/overlay_annotate 等）
- 本地 Confirm 门与物理输入即暂停的安全机制，HUD 自身从截图帧中排除
- 5 角色推理路由（Speech/Brain/Decide/Motor/Verify），仅 Brain 必需

## 适用场景

- 让 Claude Code/Codex 等 Agent 直接操作我的桌面完成 GUI 任务
- 用本地 Ollama 模型做不出机器的桌面自动化会话
- 在 Linux Wayland/X11 环境给 AI 添加屏幕观察与鼠标键盘控制能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: DeskDive gives any AI model (or existing coding agent) low-latency screen observation, pointer/keyboard control, an
> L74: |**Coding agent MCP**|`deskdive connect claude-code` Also: `codex`, `opencode`, `cursor`|Registers `deskdive mcp` w
> L83: DeskDive is split into four layers: entry points (`ui`, `cli`, `mcp`, `uplink`, native HUD/tray), a single-writer r

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 4826
    line [140, 2104, 3115, 3893, 4400]
```

2026-12-17 140 → 2026-12-21 4,400（+4,260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `760d4f5ce44f` · [字段定义](../../DATASET.md)*
