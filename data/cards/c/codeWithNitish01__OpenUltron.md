# codeWithNitish01/OpenUltron

⭐ 1,157 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**本机运行的声纹识别语音 AI 助手，只应答本人**

基于 Stanford OpenJarvis 框架构建的桌面语音助手：离线唤醒词与 faster-whisper 语音转文字、声纹识别使助手只响应本人、本地视觉模型读取屏幕截图。模型路由经 OmniRoute 网关接入 NVIDIA Nemotron 与 OpenRouter 免费档，离线时自动回退到本地 Ollama 模型。附带神经球体 HUD、Telegram 机器人、工具调用（日历、邮件、文件、浏览器自动化）与副作用审批门。Windows 提供桌面端，服务器/CLI/HUD 跨平台；需 Python 3.11-3.13、Node.js 22+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地学习声纹，仅响应主人语音，声纹文件不离开本机
- 离线唤醒词 + faster-whisper 语音转文字 + Edge/SAPI 语音合成
- OmniRoute 免费模型路由，云不可达时自动回退 Ollama 本地模型
- 秘钥/OTP/卡号在到达云模型前脱敏，副作用操作需口头确认

## 适用场景

- 用语音操控电脑的应用、音量、亮度与日历邮件
- 家庭环境中防止电视或他人声音误触发助手
- 断网环境下完全使用本地模型继续对话

## 场景标签

`语音 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### Your own voice AI assistant, running on your PC, for $0.
> L40: - 🔐 **Voice ID: it only listens to you.** On first start Ultron asks you to read three short sentences and learns y
> L46: - 🏠 **Local fallback.** Any Ollama model (default `qwen3.5:2b`, runs on a 4 GB GPU).

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 709
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645]
```

2026-12-02 4 → 2026-12-17 645（+641）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6074f2678ebb` · [字段定义](../../DATASET.md)*
