# itsflownium/mercury-hermes-rust-rewrite

⭐ 205 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/itsflownium/mercury-hermes-rust-rewrite) · 个人维护

**跨平台桌面 AI 助手的原生 Rust 重写版，含持久记忆**

以 Rust 重写的 Hermes Agent 桌面应用：UI 用 Iced，代理引擎（回合、流式输出、工具调用、审批、MCP、子代理）也在 Rust 内，整个应用为单一原生程序，不依赖 Electron、Tauri、Node 或捆绑 Chromium，也无需单独安装 Python 后端（仅内嵌 CPython 解释器运行 Python 插件）。支持 Windows/macOS/Linux 三平台预编译包、Reliquary 持久档案记忆、本地语音识别、定时任务、技能与 MCP 服务器接入，并可连接本地/远程/团队网关。README 注明这是独立社区项目，非 Nous Research 官方发布，且当前版本为 prerelease、未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程原生应用：无 Electron/Tauri/Node/捆绑 Chromium
- Reliquary 档案式持久记忆（Dream 日志、Identity、记忆上下文检索）
- 本地语音听写与语音对话（Windows/Linux 使用 faster-whisper）
- 支持 MCP 服务器、Python 插件、子代理与多网关连接

## 适用场景

- 在 Windows/macOS/Linux 桌面上使用带持久记忆的 AI 聊天助手
- 为代理配置工具审批、MCP 服务器与技能变更审查
- 通过团队网关实现成员注册与角色权限管理
- 让代理按 cron 例程定时收集数据或执行任务

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: A native rewrite of the Hermes Agent desktop app in Rust. The UI is Iced and the agent engine (turns, streaming, too
> L78: - **Chat:**
> L99: - **Voice:** dictation and voice conversation, recognized on this computer. macOS uses its own recognizer. Windows 

## 星数曲线

```mermaid
xychart-beta
    title "itsflownium/mercury-hermes-rust-rewrite 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 20 --> 221
    line [36, 37, 38, 133, 167, 178, 183, 193, 205]
```

2026-12-06 36 → 2026-12-17 205（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `57a7b57dd248` · [字段定义](../../DATASET.md)*
