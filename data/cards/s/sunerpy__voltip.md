# sunerpy/voltip

⭐ 175 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/sunerpy/voltip) · [官网](https://voltip.firlab.app/) · 个人维护 · 中文 README

**给四平台用户的按键说话语音打字与听写工具**

跨 Windows/Linux/macOS/Android 的按键说话听写应用：按住热键录音，经云端或本机模型识别，可用 LLM 清理文本后粘贴到焦点应用。支持个人词典、替换规则、场景化润色、语音改写、最长两小时长录音导出 SRT；Android 手机可独立工作或经端到端加密配对作为电脑的麦克风与键盘。提供一键安装脚本、安装包、无头命令行与本地 OpenAI 兼容识别服务；源码构建需 Rust、Node 22/pnpm 9 与 cmake。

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

- 云端与本地双路径识别：Qwen3-ASR、SenseVoice、Paraformer、MedASR 本地模型
- LLM 清理润色支持多家云服务及本地 Ollama，含词典、规则与场景机制
- 手机经 Noise XX 端到端加密配对作电脑麦克风/键盘，或独立听写
- 提供本地 /v1/audio/transcriptions 服务与 NVIDIA GPU vLLM 自托管部署脚本

## 适用场景

- 按住热键在任何输入框口述文字
- 会议/课程长录音转写并导出字幕
- 医疗英语听写使用 MedASR 本地模型
- 手机当电脑的无线麦克风和键盘

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Voltip is a dictation app for Windows, Linux, macOS and Android. On the computer it records while
> L40:  Qwen3-ASR 0.6B / 1.7B and Google's MedASR for English medical dictation through transcribe.cpp,
> L61: - Phone as microphone and keyboard: pair an Android phone by QR code or a 6-digit code. Hold to

## 星数曲线

```mermaid
xychart-beta
    title "sunerpy/voltip 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 126 --> 179
    line [130, 137, 138, 139, 140, 141, 142, 145, 146, 149, 150, 155, 159, 161, 163, 167, 173, 174, 175]
```

2026-11-24 130 → 2026-12-23 175（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0557d5775a4e` · [字段定义](../../DATASET.md)*
