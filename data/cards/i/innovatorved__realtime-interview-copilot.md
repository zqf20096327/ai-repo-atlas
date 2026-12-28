# innovatorved/realtime-interview-copilot

⭐ 147 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/innovatorved/realtime-interview-copilot) · [官网](https://vedgupta.in/projects/realtime-interview-copilot-desktop/) · 个人维护

**求职者本地密钥的桌面面试实时应答助手**

Electron 桌面应用，捕获系统音频并实时转写，基于转写文本或截图生成面试回答；支持 VAD 检测说话人停顿后自动应答、会话记忆、截图解题、一键总结，以及悬浮窗、屏幕共享隐藏和系统级全局快捷键。API 密钥本地 AES-256-GCM 加密存储，请求从本机直连所选服务商；使用需注册 SSO 并等待人工账号审批。macOS（Apple Silicon, 11+）提供 Homebrew 安装，Windows x64 提供 WinGet 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统音频实时转写与免手操作 Auto-Answer 自动应答
- BYOK 本地密钥：AES-256-GCM 加密，仅存于主进程
- 支持 OpenAI 及任意 OpenAI 兼容格式端点（含本地运行时）
- 屏幕共享隐藏、点击穿透悬浮窗与 OS 级全局快捷键

## 适用场景

- 在线面试中实时生成问题回答
- 会议中截图提问并生成结构化总结
- 不想点击窗口、用全局快捷键免打断地控制流程

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Desktop app for live interview assistance. Captures system audio, transcribes speech in real time, and answers quest
> L12: All AI and speech-to-text requests run directly from your computer to your chosen provider. In the desktop app, API
> L79: - **AI Provider** — Choose **OpenAI** or **OpenAI-Compatible** (works with any OpenAI-format API or local runtime),

## 星数曲线

```mermaid
xychart-beta
    title "innovatorved/realtime-interview-copilot 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-28"]
    y-axis "stars" 137 --> 148
    line [138, 139, 142, 143, 145, 146, 147, 147]
```

2026-11-25 138 → 2026-12-28 147（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5e197c0f214d` · [字段定义](../../DATASET.md)*
