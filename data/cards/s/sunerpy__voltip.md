# sunerpy/voltip

⭐ 183 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**跨平台按键说话的听写工具：语音转文字并粘贴到光标处**

Voltip 是一款运行于 Windows、Linux、macOS 与 Android 的听写应用：按键开始说话再按键停止，语音经云端或本机模型识别为文字后粘贴到当前焦点应用，并可选由 LLM 清理文本、翻译或由助手改写选中文字。识别支持 OpenAI 兼容端点与多家云服务商，也可本机运行 Qwen3-ASR、SenseVoice 等模型；Android 端可独立使用或经端到端加密配对作为电脑的麦克风与键盘。内置 AI 清理服务于 2027 年 1 月 15 日关闭，之后需自备 AI 服务。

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

- 云端或本机识别：Qwen3-ASR 0.6B/1.7B、MedASR、SenseVoice、Paraformer
- 可选 LLM 文本清理、翻译、选中文字改写助手与场景化风格
- 长达两小时的录音转写，可导出 SRT 字幕或纯文本
- Android 手机经 QR 配对作端到端加密麦克风/键盘，或独立听写

## 适用场景

- 在任意应用里按键说话，把语音直接转成文字粘贴
- 无网或隐私要求场景下用本机模型离线听写
- 录制会议或课程长录音并生成要点摘要与字幕
- 把手机当电脑的无线麦克风和键盘使用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer, press a key to
> L46: - Recognition from a cloud provider or on-device. Cloud: OpenAI, Groq, xAI Grok, Mistral AI,
> L50:  Qwen3-ASR 0.6B / 1.7B and Google's MedASR for English medical dictation through transcribe.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 137 --> 187
    line [141, 142, 145, 146, 149, 150, 155, 159, 161, 163, 167, 173, 174, 175, 176, 178, 182, 183, 183]
```

2026-11-30 141 → 2026-12-29 183（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fd755834a100` · [字段定义](../../DATASET.md)*
