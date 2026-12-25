# codeWithNitish01/OpenUltron

⭐ 3,810 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows/Android 语音 AI 助手：对话并代操作设备**

开源语音助手，覆盖 Windows 10/11 与 Android。通过唤醒词对话，提供语音识别、提醒、日历邮件读取、屏幕问答、摄像头视觉等；Pilot 模式用 AI 光标代点按、滚动和输入，发布/发送等风险操作前请求确认。模型来源支持免费 API key（NVIDIA/OpenRouter/Google）、Ollama 本地离线或手机端 Gemma；PC 与手机可经 Tailscale 二维码联动共享会话。安装依赖 uv 与 Node.js，Android 提供 APK 测试版。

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

- Pilot 模式代操作 Windows 应用与手机界面，风险操作前确认
- Ollama 本地模型实现语音助手完全离线，本地视觉模型处理屏幕截图
- PC 与手机 QR 码联动，经 Tailscale 共享 AI 与会话历史
- Wake word 唤醒与 Voice ID 声纹识别，仅响应机主语音

## 适用场景

- 语音指挥 PC 完成打开应用、查邮件、写帖等日常操作
- 让 AI 代为操作手机界面（滑动、点赞、发评论）
- 无网络环境下用本地模型保持语音助手可用
- 通过手机远程调用家中 PC 的 AI 能力

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L116: |Works without internet|Not stated|**The voice assistant does** (local model). Pilot needs a model to plan clicks.
> L183:                                    └──▶ Ollama (127.0.0.1:11434) ── local fallback + vision

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 4190
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462, 3810]
```

2026-12-02 4 → 2026-12-25 3,810（+3,806）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bdd092c28237` · [字段定义](../../DATASET.md)*
