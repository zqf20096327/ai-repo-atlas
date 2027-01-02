# codeWithNitish01/OpenUltron

⭐ 6,712 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**面向个人用户的 Windows/Android 开源语音 AI 助手**

面向 Windows 与 Android 终端用户的开源语音助手：语音问答之外提供 Pilot 模式，由 AI 驱动光标在应用与网页中点击、滚动和输入，发帖/发送/删除等风险操作前要求确认。支持唤醒词、Voice ID、本地语音识别、屏幕解读、摄像头问答与提醒事项。推理可通过免费/付费 API key、本地 Ollama 或手机端 Gemma 完成。Windows 需 uv 与 Node.js 22.22+，Android 提供 APK 测试版，尚无 Play Store 或 iOS 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Pilot 模式：AI 驱动点击/滚动/输入，风险操作前需确认
- PC 端离线唤醒词与语音识别，Voice ID 仅响应本人声音
- 支持 Ollama 本地推理与手机端 Gemma 离线运行
- PC 与手机可通过 QR code + Tailscale 联动，共享聊天历史

## 适用场景

- 语音问答日程、天气、邮件与提醒
- 让 AI 代为操作 PC 应用或手机屏幕
- 无网络环境下用本地模型保持语音助手可用
- 隐私敏感用户在本地处理屏幕截图与语音

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L70: |Works offline|✅ with Ollama|✅ with Google Gemma|
> L104: - **Three ways to think.** Your PC's brain, free keys from OpenRouter, NVIDIA or Google, or Google's Gemma on the 

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 7187
    line [8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462, 3810, 4345, 4780, 5343, 6146, 6354, 6535, 6535]
```

2026-12-04 8 → 2027-01-02 6,535（+6,527）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `cbc7308ea59a` · [字段定义](../../DATASET.md)*
