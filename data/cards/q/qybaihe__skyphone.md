# qybaihe/skyphone

⭐ 348 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护 · 中文 README

**用语音/文本让 ChatGPT Skydive 实时操控 Android/iPhone 的 Rust CLI**

单个二进制的 Rust 命令行工具，把手机屏幕经 scrcpy-server 硬件 H.264 编码后以零转码 WebRTC 推给 ChatGPT Skydive 实时计算机使用引擎，执行语音或文本指令；支持 Android 设备/模拟器/iOS（需 --features ios），提供桌面应用（Tauri 菜单栏/托盘+实时预览）、MCP 服务器与 SKILL.md 一键安装以接入 Codex、Claude Code、Cursor。Live Skydive 控制需付费 ChatGPT 订阅；无确认提示与速率限制，仅限自有或授权设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零转码 WebRTC：手机 MediaCodec 硬编码 H.264，~2% CPU、17–24 fps，SDP 门控 H.265 回退
- 原子三层几何快照（Wire→Video→Pixel），支持旋转/折叠屏热切换与多设备并发
- skyphone skill install / mcp install 一步接入 Codex、Claude Code、Cursor，doctor --json 自诊断修复
- MCP 直连工具（screenshot/tap/swipe/tap_text/launch_app 等）无需 Skydive 登录即可使用

## 适用场景

- 用语音指挥手机完成设置检查、应用操作等任务
- 让编码 Agent 自主诊断并驱动手机执行有界自动化任务
- 在 MuMu/LDPlayer 等模拟器上运行 QA 与长时自动化会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L40: `skyphone skill install` and `skyphone mcp install` wire Codex, Claude Code, and Cursor in one step. Agents self-di
> L139: ### Bundled MCP Tools (`skyphone mcp`, protocol `2024-11-05`)
> L196: |Capability|Android (USB / Wireless)|Emulators (MuMu / LDPlayer / Nox / BlueStacks)|iOS (`--features ios`)|

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/skyphone 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 347 --> 349
    line [348, 348]
```

2026-12-21 348 → 2026-12-22 348（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c34175c5ff57` · [字段定义](../../DATASET.md)*
