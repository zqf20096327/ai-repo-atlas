# manu69x/tts-server-proxy

⭐ 4 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/manu69x/tts-server-proxy) · [官网](https://manu69x.github.io/tts-server-proxy/) · 个人维护

**把局域网自建 Qwen3-TTS 接入安卓系统 TTS 引擎的代理应用**

以 TextToSpeechService 形式安装的 Android 应用，将系统级 TTS 请求转发到局域网内支持 OpenAI /v1/audio/speech 格式的自建服务器，并以 PCM 流回传给任意调用系统 TTS 的应用。支持一个模型映射为一个系统语音、按语言切换、WAV 直通与 MP3 自动解码、服务器冷启动等待（读超时 420 秒）、前台服务保活与 6 次退避重试。语音文本与 API key 不离开局域网，无遥测。提供预构建 APK 与源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以系统 TTS 引擎身份出现在安卓 TTS 设置列表，任意应用可调用
- OpenAI 兼容 /v1/audio/speech 协议，支持 WAV 直通与 MP3 自动解码
- 冷启动等待、前台服务保活与 6 次递增退避重试
- 零遥测，语音、文本与 API key 全程留在局域网

## 适用场景

- 用自建 TTS 声音在手机上朗读电子书和文章
- 为无障碍场景配置家人克隆声音
- 多语言环境按语言为每个应用切换不同语音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L22: **tts-server-proxy** bridges that gap: it installs as a *first-class* `TextToSpeechService`,
> L37: ┌──────────────┐  TextToSpeech API   ┌────────────────────┐  OpenAI-compatible   ┌─────────────────────┐
> L43: The app speaks OpenAI's audio-speech dialect:

## 星数曲线

```mermaid
xychart-beta
    title "manu69x/tts-server-proxy 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0b1813fe0d6a` · [字段定义](../../DATASET.md)*
