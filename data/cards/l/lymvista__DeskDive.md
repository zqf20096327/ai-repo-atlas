# lymvista/DeskDive

⭐ 5,363 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://lymvista.github.io/DeskDive/) · 个人维护 · 中文 README

**让任意 AI 模型低延迟观察与控制 Linux/macOS/Windows 桌面的 Rust 工具**

以单个约 10–14 MB 的 Rust 二进制提供桌面控制：为任意 AI 模型或编码 agent 提供屏幕观察、指针/键盘控制与穿透式 HUD 覆盖，无 Electron 外壳。四层架构含单写入常驻 daemon 与 5 角色推理路由（仅 Brain 必需，motor/verify 默认零 CUDA）。物理键鼠输入立即暂停自动化，高风险操作需本地 Confirm 点击，MCP 调用方无法批准或绕过。支持独立运行、MCP 接入编码 agent 及 CLI/本地 ACP 三种模式。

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

- <6ms 屏幕捕获，单二进制覆盖 Linux (X11/Wayland)、macOS、Windows
- 6 个 MCP 工具接入 Claude Code/Codex/OpenCode/Cursor 等
- 本地 Confirm 门与物理输入暂停的安全机制
- TUI 8 种语言、19 条支持 --json 的 CLI 命令

## 适用场景

- 让编码 agent 通过 MCP 操控桌面完成 GUI 自动化任务
- 本地离线运行（Ollama + Whisper）不向外部发送数据
- 用任意模型做带人工确认门控的桌面操作代理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Native Rust open-source desktop control for Linux, macOS, and Windows.**
> L27: DeskDive gives any AI model (or existing coding agent) low-latency screen observation, pointer/keyboard control, an
> L75: |**Coding agent MCP**|`deskdive connect claude-code` Also: `codex`, `opencode`, `cursor`, `antigravity`|Registers `

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 5885
    line [140, 2104, 3115, 3893, 4400, 4955, 5363]
```

2026-12-17 140 → 2026-12-23 5,363（+5,223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ce9be6b876a1` · [字段定义](../../DATASET.md)*
