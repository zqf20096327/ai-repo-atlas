# lymvista/DeskDive

⭐ 6,099 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://deskdive.dev/) · 组织维护 · 中文 README

**给 AI 模型/编码代理的低延迟桌面操控工具，替代 OpenAI Skydive**

Rust 编写的桌面控制工具：向任意 AI 模型或既有编码代理提供屏幕捕获（<6 ms）、指针/键盘控制与点击穿透 HUD 覆盖层，无 Electron、默认无需 CUDA。安全机制包括物理输入即暂停、双 Escape/HUD 即停、本地 Confirm 确认门（MCP 调用方无法批准或绕过）、HUD 自身帧排除。三种使用模式：独立 TUI/CLI、MCP 接入编码代理、本地 ACP。以约 10–14 MB 单二进制分发，MIT OR Apache-20 双许可，支持 Linux X11/Wayland、macOS、Windows。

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

- ~10–14 MB 单二进制，覆盖 Linux/X11、Wayland、macOS、Windows
- 6 工具 MCP 服务器可注册到 Claude Code/Codex/Cursor 等代理
- 物理输入即暂停 + 本地 Confirm 确认门，外部 MCP 客户端不可批准
- 5 角色推理路由（仅 Brain 必需），默认 motor/verify 零 CUDA

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 直接操控我的桌面
- 在本地用 Ollama 模型做屏幕观察与自动化，不依赖云 API
- 需要破坏性操作本地确认门的 GUI 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: DeskDive gives any AI model (or existing coding agent) low-latency screen observation, pointer/keyboard control, an
> L75: |**Coding agent MCP**|`deskdive connect claude-code` Also: `codex`, `opencode`, `cursor`, `antigravity`, `github-co
> L84: DeskDive is split into four layers: entry points (`ui`, `cli`, `mcp`, `uplink`, native HUD/tray), a single-writer r

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 6694
    line [140, 2104, 3115, 3893, 4400, 4955, 5363, 5806, 6099]
```

2026-12-17 140 → 2026-12-25 6,099（+5,959）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a93cd2c2887d` · [字段定义](../../DATASET.md)*
