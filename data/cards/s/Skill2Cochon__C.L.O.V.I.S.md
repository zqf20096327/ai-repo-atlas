# Skill2Cochon/C.L.O.V.I.S

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Skill2Cochon/C.L.O.V.I.S) · [官网](https://clovis-app.vercel.app) · 个人维护 · 中文 README

**Android 开源语音助手：对话式操控手机应用，可自选 AI 模型**

面向 Android 11+ (arm64) 的开源语音助手，通过无障碍服务读取屏幕、点击、输入，实现代发消息、拨打电话、播放音乐、设定时器等操作。唤醒词检测、说话人校验与听写均在本地运行，LLM 调用默认 DeepSeek，也可配置 Claude/Mistral/Gemini/OpenAI/Groq/OpenRouter 或本地 on-device 服务器。内置 10 种语言。内置 10 种语言。限制：目前仅在一台手机上验证过，APK 为早期版本，唤醒词模型许可证为 CC BY-NC-SA 4.0（非商用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地唤醒词检测与听写，可切换云端或本地 LLM 后端
- 通过 Android 无障碍服务代操作应用，发送他人消息前需用户确认
- 内置银行/加密货币/认证应用 blocklist 与密码字段保护等代码级安全规则
- 10 种界面语言

## 适用场景

- 语音指令代发消息、拨打电话、设定时器
- 需要自选 LLM 提供商（含本地服务器）的 Android 语音助手
- 无障碍场景下的手机语音操作

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Clovis, a voice assistant on your phone.** You talk to it, it does things in your apps. Free, open source, with t
> L24: - **Hears you locally.** The wake word and the speaker check run on the phone, and so does dictation with the engin
> L27: - **Uses your key, your model — or a local on-device LLM.** DeepSeek by default, or Claude, Mistral, Gemini, OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "Skill2Cochon/C.L.O.V.I.S 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-15 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a74ae52b32c2` · [字段定义](../../DATASET.md)*
