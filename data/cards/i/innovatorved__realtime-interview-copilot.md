# innovatorved/realtime-interview-copilot

⭐ 147 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/innovatorved/realtime-interview-copilot) · [官网](https://vedgupta.in/projects/realtime-interview-copilot-desktop/) · 个人维护

**为求职者提供实时面试音频转录与自动作答的桌面应用**

基于 Electron 的桌面应用（macOS/Windows），捕获系统音频并实时转录，依据转录内容或屏幕截图生成面试回答。用户自带 API 密钥（BYOK），请求从本机直连所选服务商；密钥在本机以 AES-256-GCM 加密存储于 Electron 主进程。支持 VAD 检测说话停顿后自动作答、整场通话摘要、简历/笔记置顶的会话记忆、画中画悬浮条与屏幕共享隐藏，通过 OS 级全局快捷键免焦点操作。后端仅处理登录、账号审批、可选云端笔记与匿名使用统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时系统音频转录，支持 Deepgram 流式或 OpenAI 兼容语音接口
- VAD 检测说话停顿后自动作答，或按需点击/按键生成回答
- API 密钥本机 AES-256-GCM 加密存储，请求直连所选服务商
- 画中画悬浮条、屏幕共享隐藏与 OS 级全局快捷键

## 适用场景

- 面试过程中实时获取问题转录与参考答案
- 会议或通话结束后一键生成结构化摘要
- 希望语音服务与 LLM 请求不经第三方服务器中转

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Desktop app for live interview assistance. Captures system audio, transcribes speech in real time, and answers quest
> L12: All AI and speech-to-text requests run directly from your computer to your chosen provider. In the desktop app, API
> L50: - **Hands-Free Auto-Answer** — Toggle **Auto-Answer** (`OFF` / `ON`) in Full or Compact mode to detect when the spe

## 星数曲线

```mermaid
xychart-beta
    title "innovatorved/realtime-interview-copilot 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 137 --> 148
    line [138, 139, 142, 143, 145, 146, 147, 147]
```

2026-11-23 138 → 2026-12-26 147（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `02fe5ed80fc0` · [字段定义](../../DATASET.md)*
