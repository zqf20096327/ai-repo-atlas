# sarvarbekabdupattoyev/dictator-win

⭐ 819 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sarvarbekabdupattoyev/dictator-win) · [官网](https://diktator.uz/) · 个人维护

**Windows 上的 AI 代理：语音听写、代管 Telegram、控制电脑**

Telegram macOS 版 Dictator 的 Windows 移植。内置 Hermes Agent 在本机运行：按授权代用户读写 Telegram 消息、通过 UI Automation/PowerShell 控制 Windows，并把语音听写输入任意应用。支持原生与 Docker 隔离两种运行模式，所有模型请求经本地代理转发；Telegram 操作遵循 Allow/Ask/Never 规则，对陌生人消息触发的风险操作有注入防护。提供 Inno Setup 安装包（约 4 MB，后续自行下载组件）、静默安装参数与 MCP 服务器（供 Claude Code/Desktop 调用）。支持乌兹别克语、英语、俄语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音听写可输入任意应用，Whisper 模型按 GPU 自动选择 large-v3-turbo 或 small
- Telegram 账号代管，操作遵循 Allow/Ask/Never 权限规则与注入防护
- 原生/Docker 双运行模式，Docker 模式支持离线（--network none）
- 安装包自动下载并校验（SHA-256/pinned）uv、Python、Hermes Agent 等组件

## 适用场景

- 在任何 Windows 应用里用语音输入文字
- 用自己的 Telegram bot 远程指挥电脑上的代理
- 以受限权限让代理代为处理 Telegram 消息
- 向 Claude Code/Desktop 暴露 dictator MCP 工具

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: A Windows port of Telegram's Dictator for macOS. An AI agent
> L13: behalf (within the permissions you give it), controls Windows, and types your voice dictation into any app. You tal
> L26:  agent controls the computer: full control (native) or isolation (Docker).

## 星数曲线

```mermaid
xychart-beta
    title "sarvarbekabdupattoyev/dictator-win 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 750 --> 759
    line [751, 758, 755, 755]
```

2026-12-05 751 → 2026-12-08 755（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6d663b61571f` · [字段定义](../../DATASET.md)*
