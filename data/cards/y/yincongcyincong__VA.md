# yincongcyincong/VA

⭐ 113 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/yincongcyincong/VA) · 个人维护 · 中文 README

**给 AI agent 会话配上可语音交互的 3D 桌面头像**

VA 是一款 macOS/Windows 开源桌面应用，为已有的 Codex、Claude Code、DeepSeek Harness agent 会话提供悬浮 3D 头像：通过麦克风对话，头像显示并朗读回复，说话时可做动作。支持自带 VRM 模型、本地克隆语音（ZipVoice/GPT-SoVITS/CosyVoice2）、自定义动作与表情；agent 可通过 CLI 或 MCP 控制头像、拍照，AstrBot 与 OpenClaw 插件可在桌面展示频道回复并回传头像自拍。限制：macOS 端豆包实时字幕需 macOS 26；构建 macOS 版需 Xcode 与对应 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接已有 Codex/Claude Code/DeepSeek Harness 会话并语音朗读回复
- 支持本地语音克隆（ZipVoice、GPT-SoVITS、CosyVoice2）与口型同步
- CLI 与 MCP 工具（va_start/va_photo 等）供 agent 控制头像与拍照
- 内置动作库：9 种舞蹈、语音姿态、问候、情绪、互动等分类

## 适用场景

- 给本地运行的 coding agent 会话加一个能说话的 3D 头像
- 让 AstrBot/OpenClaw 机器人在桌面展示回复并回传头像自拍
- 用自带 VRM 模型定制桌面助手的外观与动作

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: VA is an open-source desktop app for macOS and Windows that gives your AI agent a floating 3D avatar. Connect an exi
> L7: Bring your own 3D model, clone a voice locally, and customize actions and expressions. Agents can control the avatar
> L63: To run or build from source, install Node.js 22.12 or newer and run `npm ci` in the repository. Building the Swift 

## 星数曲线

```mermaid
xychart-beta
    title "yincongcyincong/VA 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 5 --> 122
    line [14, 22, 30, 38, 48, 62, 80, 87, 91, 97, 107, 109, 112, 113]
```

2026-12-03 14 → 2026-12-26 113（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e547d7f665d4` · [字段定义](../../DATASET.md)*
