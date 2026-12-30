# codeWithNitish01/OpenUltron

⭐ 6,146 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**免费开源的 Windows/Android 语音 AI 助手，可代操作设备**

面向 Windows 10/11 与 Android 的语音助手：语音提问获得语音回答，开启 Pilot 模式后由 AI 驱动鼠标/触屏完成点击、滚动与输入，发布、发送、删除等高风险操作前先询问用户。支持唤醒词、语音 ID、屏幕问答（本地视觉模型）、相机问答、记忆与日程。模型侧三种方式：链接 PC、OpenRouter/NVIDIA/Google 免费密钥、或手机端 Gemma 离线运行；PC 端语音识别与唤醒词离线运行。Android 为测试版 APK，无 Play Store 或 iOS 版本。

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

- Pilot 模式驱动 Windows 应用与网站（红光标、Esc 两次停止），Android 端拒绝银行/支付/密码类应用
- 本地离线路径：唤醒词与语音识别离线，PC 端可配 Ollama，手机端 Gemma 可飞行模式运行
- 手机与 PC 通过 QR 码经 Tailscale 互联，共享聊天历史
- 密钥经 Android Keystore 加密，卡号与一次性码发送前被清洗

## 适用场景

- 动口不动手：语音查询天气、邮件、日历并让 AI 代点代输
- 手机端说一句话自动滚动点赞评论，发布前需确认
- 完全离线/飞行模式下用本地模型继续对话

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Talk to your PC or your phone. It answers. Then it does the work.
> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L78: - **Pilot.** It drives Windows apps and websites with its own red cursor, and reuses the windows and tabs you alrea

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 6760
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462, 3810, 4345, 4780, 5343, 6146]
```

2026-12-02 4 → 2026-12-30 6,146（+6,142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5ee038f18635` · [字段定义](../../DATASET.md)*
