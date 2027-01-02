# sunerpy/voltip

⭐ 186 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**跨平台按键说话语音输入工具：说话即转文字**

面向 Windows/macOS/Linux/Android 的按住说话听写应用：按键开始/结束录音，经云端或本地模型识别后将文本粘贴到当前焦点应用，可选 LLM 清洗、翻译、语音改写选中文本；支持词典、按应用切换场景、最长两小时长录音导出 SRT。云端接入多家语音识别服务商，本地支持 Qwen3-ASR、SenseVoice、Paraformer 等模型；Android 手机可独立使用或端到端加密配对作电脑麦克风/键盘。内置 AI 清洗服务于 2027 年 1 月 15 日关闭，届时需自备 AI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云端或本地识别：Qwen3-ASR/SenseVoice/Paraformer 离线运行，GPU（Vulkan/Metal）或 CPU
- LLM 文本清洗、翻译与语音编辑助手，支持 OpenAI 兼容端点
- Android 手机端到端加密配对为电脑麦克风与键盘，也可独立听写
- 长录音边说边转写，导出 SRT 字幕；本地开放 OpenAI 兼容转写接口

## 适用场景

- 在任何应用里按键说话代替打字输入
- 开会/访谈长录音后生成带字幕的文稿
- 用语音让 AI 改写或翻译选中的文本
- 无网环境下用本地模型离线听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer, press a key to
> L48: - Recognition from a cloud provider or on-device. Cloud: OpenAI, Groq, xAI Grok, Mistral AI,
> L52:  Qwen3-ASR 0.6B / 1.7B and Google's MedASR for English medical dictation through transcribe.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 141 --> 190
    line [145, 146, 149, 150, 155, 159, 161, 163, 167, 173, 174, 175, 176, 178, 182, 183, 184, 185, 186, 186]
```

2026-12-04 145 → 2027-01-02 186（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ec4aedc3e50d` · [字段定义](../../DATASET.md)*
