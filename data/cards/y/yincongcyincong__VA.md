# yincongcyincong/VA

⭐ 113 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/yincongcyincong/VA) · 个人维护 · 中文 README

**给桌面 AI agent 会话加 3D 头像与语音交互的应用**

VA 是一个 macOS/Windows 桌面应用，为已有的 Codex、Claude Code 或 DeepSeek Harness 会话提供悬浮 3D 头像层：通过麦克风对话，头像朗读回复并配合动作与表情。支持用户自带 VRM 模型、本地克隆声音（ZipVoice/GPT-SoVITS/CosyVoice2）、CLI 与 MCP 控制头像动作与拍照，并可通过 AstrBot/OpenClaw 插件将回复显示在桌面并回传头像自拍。安装方式为 DMG/便携 ZIP，源码运行需 Node.js 22.12+，macOS 构建需 Xcode 命令行工具与 macOS 26 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接既有 Codex/Claude Code/DeepSeek Harness 会话并提供语音输入与朗读
- 支持自带 VRM 模型、骨骼动画、唇形同步与表情
- CLI 与 MCP 工具控制动作、表情、拍照与 selfie
- AstrBot 与 OpenClaw 插件支持桌面显示回复与回传头像照片

## 适用场景

- 给已有的 Codex 或 Claude Code 会话配上会说话的 3D 桌面头像
- 用语音打断并与本地 agent 对话
- 让 agent 通过 MCP 操控头像跳舞或自拍发回聊天频道

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: VA is an open-source desktop app for macOS and Windows that gives your AI agent a floating 3D avatar. Connect an exi
> L7: Bring your own 3D model, clone a voice locally, and customize actions and expressions. Agents can control the avatar

## 星数曲线

```mermaid
xychart-beta
    title "yincongcyincong/VA 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 5 --> 122
    line [14, 22, 30, 38, 48, 62, 80, 87, 91, 97, 107, 109, 112, 113, 113]
```

2026-12-03 14 → 2026-12-30 113（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2ff0fce91ad7` · [字段定义](../../DATASET.md)*
