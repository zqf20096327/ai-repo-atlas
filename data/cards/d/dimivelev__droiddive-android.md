# dimivelev/droiddive-android

⭐ 6 · Kotlin · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dimivelev/droiddive-android) · 个人维护

**Android 无障碍语音+屏幕 AI agent，说话即可操控手机**

运行在 Android 手机上的开源实时语音 agent 应用：通过 Live API WebSocket 将麦克风音频（16 kHz PCM）与屏幕帧（≤1 FPS JPEG）流式发送到 Gemini 4 Live，模型语音回答并可在屏幕上绘制穿透式标注（框/圈/箭头/文字），并通过 AccessibilityService 执行点击、长按、滑动、输入、按键与打开应用等 13 个工具调用。需要用户自备 Gemini API key，处理在云端进行；Android 14+ 使用窗口捕获避免 HUD 入帧，低版本回退 MediaProjection。默认含加密存储 key、银行/支付等界面黑名单等护栏。当前为 hackathon 预览（debug 签名 alpha）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音对话+屏幕帧流式发送到 Gemini 4 Live，语音回答与实时字幕
- 通过 Accessibility 执行点击/滑动/输入/打开应用，tap 自动吸附到附近控件并回报实际命中
- 点击穿透的墨水标注（框/圈/箭头/文字）叠加在其他应用上
- 回声门控发送静音 PCM，避免自我打断；手动 mic/Interrupt 按钮控制话轮

## 适用场景

- 对着手机提问屏幕上看不懂的报错或设置项，并获得语音+圈点标注指引
- 口述让 agent 打开应用并代为输入文字（草稿需本人确认发送）
- 无 PC、无 root 环境下用语音操控手机界面

## 场景标签

`GUI 自动化` `语音 Agent` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Talk or type to your phone: a Gemini 4 Live agent sees your screen, answers aloud, draws click-through annotations
> L48: - **Live voice conversation with Gemini 4 Live** (`models/gemini-4-live` over the Live API WebSocket `BidiGenerateC
> L51: - **Operates the phone via Accessibility:** tap by label (`tap_text`) or coordinates, long-press, swipe/scroll, typ

## 星数曲线

```mermaid
xychart-beta
    title "dimivelev/droiddive-android 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-23 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eabdb7e07e7b` · [字段定义](../../DATASET.md)*
