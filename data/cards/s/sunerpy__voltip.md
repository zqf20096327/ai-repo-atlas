# sunerpy/voltip

⭐ 178 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**跨平台按键说话听写工具，本地或云端语音转文字并粘贴到光标处**

面向 Windows、Linux、macOS 和 Android 的听写应用：按键开始录音再按结束，语音经云端或本地模型识别为文本并粘贴到当前应用，可选 LLM 清理文本，支持翻译、改写选中文本的助手、个人词典、替换规则与按前台应用切换的场景配置。支持最长两小时录音并导出 SRT 字幕；Android 手机可独立工作，或经 QR 码配对、端到端加密充当电脑的麦克风和键盘。安装脚本按平台选择安装包并校验 SHA256。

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

- 本地识别支持 Qwen3-ASR 0.6B/1.7B、MedASR、SenseVoice、Paraformer，GPU 用 Vulkan/Metal，否则 CPU
- 云端接入十余家语音识别服务及任意 OpenAI 兼容端点，边说边识别
- 手机端到端加密配对作电脑麦克风/键盘，或独立完成识别与 AI 清理
- 本地开放 OpenAI 兼容 /v1/audio/transcriptions 服务，可无桌面部署到 Linux 服务器

## 适用场景

- 在任何应用里按键说话，把语音直接转成光标处的文字
- 离线环境下用本地 ASR 模型听写，音频不出本机
- 录长会议音频并导出 SRT 字幕或摘要
- 把 Android 手机当作电脑的无线麦克风和键盘

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer, press a key to
> L45: - Recognition from a cloud provider or on-device. Cloud: OpenAI, Groq, xAI Grok, Mistral AI,
> L49:  Qwen3-ASR 0.6B / 1.7B and Google's MedASR for English medical dictation through transcribe.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 136 --> 181
    line [139, 140, 141, 142, 145, 146, 149, 150, 155, 159, 161, 163, 167, 173, 174, 175, 176, 178]
```

2026-11-27 139 → 2026-12-26 178（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `82037a7320fa` · [字段定义](../../DATASET.md)*
