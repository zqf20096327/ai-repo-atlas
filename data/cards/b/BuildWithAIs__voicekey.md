# BuildWithAIs/voicekey

⭐ 189 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/BuildWithAIs/voicekey) · [官网](https://buildwithais.github.io/voicekey/) · 组织维护 · 中文 README

**按键说话的本地语音转文字输入工具，支持 Windows/macOS/Linux**

基于 Electron 的桌面按住说话（push-to-talk）语音输入应用：按住全局快捷键录音，松开后在本机用可下载的 ONNX 模型转写，将文本插入当前焦点应用。提供三种识别模式（Qwen3-ASR-0.6B 高精度、X-ASR 实时预览、SenseVoiceSmall 标准），带个人词典提示、可选 LLM 文本清理与划词翻译、本地历史记录与成就面板。当前构建未签名，安装时可能触发 SmartScreen/Gatekeeper 提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先转写：ONNX 模型在设备端处理音频，无需 ASR API key
- 三种本地模型模式：Qwen3-ASR、X-ASR 实时预览、SenseVoiceSmall
- 可选接入 OpenAI/Anthropic/DeepSeek/TokenDance/OpenRouter 做文本清理与翻译
- 模型下载按地区优先选择 hf-mirror.com/ModelScope 或 Hugging Face

## 适用场景

- 在任何应用中按快捷键语音输入文字
- 中英混合语音的本地离线转写
- 选中文本一键翻译并原地替换
- 需要本地保留语音历史记录的隐私场景

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Privacy-first push-to-talk voice input for Windows, macOS, and Linux.
> L32: - **Local-first transcription** — raw audio is processed on your device with downloadable ONNX
> L64: |**High accuracy**|Qwen3-ASR-0.6B int8|Transcribes on release and handles mixed Chinese and English|941 MiB|

## 星数曲线

```mermaid
xychart-beta
    title "BuildWithAIs/voicekey 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 184 --> 191
    line [185, 186, 187, 186, 187, 188, 189, 190, 189, 189]
```

2026-12-02 185 → 2026-12-31 189（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `867a39d98e22` · [字段定义](../../DATASET.md)*
