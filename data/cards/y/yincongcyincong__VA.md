# yincongcyincong/VA

⭐ 113 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/yincongcyincong/VA) · 个人维护 · 中文 README

**给 AI agent 会话加上可对话的 3D 桌面形象，支持语音打断**

跨 macOS 与 Windows 的开源桌面应用，为已运行的 Codex、Claude Code 或 DeepSeek Harness 会话绑定一个悬浮 3D 形象：通过麦克风语音交互、朗读回复，并支持说话时挥手或跳舞等动作。用户可自带 VRM 模型、本地克隆音色、自定义动作与表情；Agent 可通过 CLI 或 MCP 控制形象与拍照。提供 DMG/便携 ZIP 安装包，也可用 Node.js 22.12+ 从源码运行；语音相关功能依赖系统权限与平台语音能力（如 Doubao 字幕需 macOS 26）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接已有 Codex / Claude Code / DeepSeek Harness 会话并语音对话
- 支持语音打断与口型同步的本地 3D 形象（VRM）
- CLI 与 MCP 工具（va_start/va_say/va_photo 等）供 Agent 控制形象
- 本地音色克隆支持 ZipVoice、GPT-SoVITS、CosyVoice2

## 适用场景

- 写代码时通过语音与本地运行的 agent 会话免手交互
- 给自己的 VRM 角色配上动作、表情和朗读
- 让聊天机器人（AstrBot/OpenClaw）向桌面形象发消息并取回自拍

## 场景标签

`编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: VA is an open-source desktop app for macOS and Windows that gives your AI agent a floating 3D avatar. Connect an exi
> L7: Bring your own 3D model, clone a voice locally, and customize actions and expressions. Agents can control the avatar
> L146: - Agents that support Agent Skills can load va-desktop and use the CLI or MCP.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3c2289bf3bf3` · [字段定义](../../DATASET.md)*
