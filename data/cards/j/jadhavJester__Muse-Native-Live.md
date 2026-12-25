# jadhavJester/Muse-Native-Live

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jadhavJester/Muse-Native-Live) · [官网](https://muse.ai) · 个人维护

**Windows 语音助手：喊'Jarvis'唤醒 muse.ai 个人代理**

面向 Windows 用户的常驻语音助手，通过离线唤醒词（Vosk）触发后调用个人 muse.ai 账户执行语音交互。语音识别与合成使用 Gemini Live API，支持 85+ 语言 STT 与多模型 TTS 轮换（配额用尽时回退 edge-tts）。提供语音控制媒体播放、应用启动、系统操作等本地功能，并可连接 muse.ai VM 处理 Gmail、GitHub 等任务。安装提供 Windows 一键脚本与 pip 两种途径，含交互式配置向导与后台服务管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线唤醒词（Vosk，约 40MB，空闲零 API 成本）支持自定义词
- Gemini Live STT/TTS，TTS 模型自动轮换并回退 edge-tts
- 语音控制 YouTube/Spotify、应用、音量、定时器等本地操作
- Windows 后台服务：开机自启、日志轮转、休眠后麦克风恢复

## 适用场景

- 在 Windows 上用语音打开应用、播放音乐、查系统信息
- 通过语音触发 muse.ai 账户的自动化任务并异步播报结果
- 自定义唤醒词实现免按键唤醒助手

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **An always-on, Siri/Alexa-style Jarvis voice assistant for Windows powered by your personal muse.ai account and Gem
> L51: - **Offline Custom Wake Word:** Runs locally via Vosk (`~40 MB`, zero idle API cost) and wakes with a resonant Siri
> L67: - **Gemini TTS Priority + Fallback:** Uses `gemini-3.8-flash-lite-tts` first, rotates across all 5 Gemini TTS model

## 星数曲线

```mermaid
xychart-beta
    title "jadhavJester/Muse-Native-Live 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7f8fef594687` · [字段定义](../../DATASET.md)*
