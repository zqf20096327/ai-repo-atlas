# denishark333/SerialClipPRO-Local-AI

⭐ 129 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/denishark333/SerialClipPRO-Local-AI) · [官网](https://www.serialclip.pro/) · 个人维护

**主播/创作者的本地 VOD 自动切条工具：AI 挑片段并生成竖版视频**

Windows 桌面应用，将 Twitch、YouTube、Kick 的 VOD 及本地视频处理为竖版 9:16 短视频：AI 依评分挑选片段并给出字幕、标题、发布文案，支持播客分屏、人脸追踪取景、去静默的 Free Mode 与批量视频队列。AI 默认本地运行（Ollama + Whisper），也可换用 Gemini、ChatGPT 账号或任意 OpenAI 兼容地址；无显卡时可用无 AI 的 My segments 模式。通过安装包分发，安装器自动配置 FFmpeg、Node.js、Ollama 与 Whisper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认本地 AI：Ollama 选段 + Whisper 转写，语音文本不出本机
- 可选 Gemini/ChatGPT/OpenAI 兼容地址作为选段 AI
- GPU 渲染支持 NVIDIA NVENC、AMD AMF 与 Intel QuickSync
- 手机扫码在浏览器中操作，处理仍在 PC 端完成

## 适用场景

- 直播 VOD 自动切成竖版短视频发 Shorts/Reels/TikTok
- 播客录像按镜头与人脸自动切近景或分屏
- 无直播的口播创作者用 Free Mode 生成带动画字幕的视频

## 场景标签

`AI 写作` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L22: Long streams and no time to edit? Serial ClipPRO analyzes your VODs and prepares vertical clips while you are away 
> L55: |**Local AI** (default)|Runs on your PC with Ollama. The speech text does not leave it.|
> L69: 2. Under **Components**, select the AI model according to the table above. The installer downloads and sets up ever

## 星数曲线

```mermaid
xychart-beta
    title "denishark333/SerialClipPRO-Local-AI 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 112 --> 130
    line [113, 115, 117, 121, 123, 127, 129, 129]
```

2026-12-23 113 → 2027-01-02 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9ec655a263fd` · [字段定义](../../DATASET.md)*
