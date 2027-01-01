# sunerpy/voltip

⭐ 186 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**按键说话的跨平台语音听写工具，本地或云端识别**

面向 Windows、Linux、macOS 与 Android 的按住即说话听写应用：按键开始/结束，语音经云端服务商或本机模型识别后粘贴到当前焦点应用；可选 LLM 润色、翻译、语音问答与改写选中文本。支持词典、场景切换、最长两小时录音并导出 SRT 字幕；Android 手机可独立使用或经 QR 配对为电脑的加密麦克风与键盘。提供一键安装脚本、多种安装包与无头命令行接口。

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

- 本地识别：Qwen3-ASR 0.6B/1.7B、SenseVoice、Paraformer（transcribe.cpp/sherpa-onnx）
- 云端识别接入十余家服务商及任意 OpenAI 兼容端点
- 手机经端到端加密（Opus）配对作为电脑麦克风与键盘
- 无头 CLI：模型下载、文件转录、列出可用 GPU

## 适用场景

- 在任意应用中按键口述文字代替打字
- 离线环境下用本机模型识别且音频不出机
- 录长音频并导出 SRT 字幕
- 用手机作电脑的远程麦克风和键盘

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer, press a key to
> L54: - Recognition from a cloud provider or on-device. Cloud: OpenAI, Groq, xAI Grok, Mistral AI,
> L58:  Qwen3-ASR 0.6B / 1.7B and Google's MedASR for English medical dictation through transcribe.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 141 --> 190
    line [145, 146, 149, 150, 155, 159, 161, 163, 167, 173, 174, 175, 176, 178, 182, 183, 184, 185, 186]
```

2026-12-03 145 → 2027-01-01 186（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d7732898dac3` · [字段定义](../../DATASET.md)*
