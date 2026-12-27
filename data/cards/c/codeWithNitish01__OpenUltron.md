# codeWithNitish01/OpenUltron

⭐ 4,780 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows/Android 语音 AI 助手，可代操作设备，本地运行**

面向 Windows 10/11 与 Android 的开源语音助手：语音问答、提醒、日历/Gmail 读取、摄像头识物等，并可通过 Pilot 模式用虚拟光标代用户点击、滚动和输入，发布/支付/删除等高风险操作前先征询确认。本地唤醒词与语音识别离线运行，支持 Ollama 本地模型、NVIDIA/OpenRouter/Google 免费 key 或手机端 Gemma；PC 与手机可经 Tailscale/QR 码互联共享会话。安装需 uv 与 Node.js 22.22+，Android 提供 APK 测试版。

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

- Pilot 模式驱动 Windows 应用与网页，风险操作前询问 Yes/No
- 唤醒词、语音转文字与声纹识别本地离线运行
- 三种推理途径：本机 Ollama、免费 API key、手机端 Gemma（2.5 GB 一次性下载）
- PC 与手机 QR 码互联，经 Tailscale 共享工具与聊天历史

## 适用场景

- 通过语音让助手操作 PC 或手机上的应用
- 不想订阅付费助手、用免费 key 或本地模型运行
- 需要风险操作前确认的自动化点击/输入

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Talk to your PC or your phone. It answers. Then it does the work.
> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L67: |Works offline|✅ with Ollama|✅ with Google Gemma|

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 5257
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462, 3810, 4345, 4780]
```

2026-12-02 4 → 2026-12-27 4,780（+4,776）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `eab235c97665` · [字段定义](../../DATASET.md)*
