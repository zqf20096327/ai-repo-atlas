# Saxo0213/LineBridge

⭐ 64 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Saxo0213/LineBridge) · 个人维护 · 中文 README

**让 AI agent 读写 Windows LINE 消息的本机 MCP server**

面向 Windows 的本机 MCP server，通过 UI 自动化驱动用户已登录的官方 LINE 客户端，向 Claude Code、Codex 等 agent 提供 7 类工具：列出聊天室、按关键词/时间段读消息、读取附件路径、打开聊天窗口、发送文字与文件。权限按聊天室分级（hidden/read/confirm/auto），带全局停送开关与发送日志；数据只存本机。另提供通话控制工具、来电事件经 ACP 触发自建 agent、单向音视频 WebSocket 串流，但语音识别与接听决策需用户自建 agent。仅支持 Windows x64、单一登录账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 127.0.0.1 本机 MCP server（默认端口 38571）暴露 7 个读写 LINE 的工具
- 按聊天室的四级权限（hidden/read/confirm/auto）与全局停送开关、发送日志
- 来电/新消息事件可经 ACP 启动用户自设的 agent，并提供 16 kHz PCM16 音频与 JPEG 帧串流
- 免安装 zip 解压即用，数据存于 %LOCALAPPDATA%

## 适用场景

- 让 Claude Code 代读并摘要 LINE 群里的当日消息
- 在仪表板逐聊天室审批后才允许 agent 代发消息
- 自建语音 agent 接听指定聊天室的 LINE 来电

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: LineBridge is a local MCP server for Windows. It lets an agent (Claude Code, Codex) use the official Windows LINE ap
> L39: LineBridge runs an MCP server on `127.0.0.1` (default port `38571`, local connections only).
> L49: |Tool|Use|

## 星数曲线

```mermaid
xychart-beta
    title "Saxo0213/LineBridge 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 20 --> 68
    line [24, 49, 50, 62, 63, 64]
```

2026-12-18 24 → 2026-12-24 64（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f501f3d865a5` · [字段定义](../../DATASET.md)*
