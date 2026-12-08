# Natively-AI-assistant/natively-cluely-ai-assistant

⭐ 3,472 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) · [官网](https://heynatively.com) · 组织维护

**本地运行的 AI 面试辅助与会议记录助手，免机器人入会**

面向求职者与会议参与者的桌面应用：从本机采集音频（无需机器人加入 Zoom/Google Meet/Teams），实时转写并生成会议纪要、行动项、跟进邮件草稿；面试场景下通过快捷键截屏并在悬浮窗中给出解题思路与代码。语音识别在设备端运行（ONNX 优化的 Whisper/Moonshine/Parakeet 模型，CoreML/Metal/DirectML 加速），本地 RAG 用 SQLite 向量检索历史会议。可用内置订阅、自带 API key 或 Ollama 本地模型，个人/教育/非商业用途免费，商业用途需付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端语音转写：Whisper、Moonshine、Parakeet 等 ONNX 模型，25 种语言
- 无机器人会议记录：本机采集麦克风与系统音频，实时转写并生成纪要
- 悬浮窗面试辅助：快捷键截屏后给出思路、代码与复杂度分析
- 本地 RAG：SQLite 向量检索，支持跨历史会议提问与 PDF/DOCX 上下文

## 适用场景

- 面试中实时获取解题思路与代码参考
- 会议结束后自动生成纪要、行动项与跟进邮件
- 课上录音并按讲义文件做严格出处的问答
- 用 Ollama 本地模型与设备端转写保持数据不出本机

## 场景标签

`AI 助手` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L98: Natively is a full AI meeting note taker too, in the same app. It records the call from your own computer (your mic
> L107: - **Runs your way:** fully on your computer with Ollama and on-device speech, on your own API key with no subscrip
> L128: - **Local Whisper STT (On-Device):** 100% on-device speech-to-text using optimized ONNX models (Moonshine-tiny, Mo

## 星数曲线

```mermaid
xychart-beta
    title "Natively-AI-assistant/natively-cluely-ai-assistant 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3188 --> 3489
    line [3213, 3236, 3261, 3278, 3287, 3291, 3305, 3316, 3325, 3336, 3346, 3353, 3360, 3366, 3369, 3388, 3397, 3403, 3405, 3410, 3419, 3427, 3437, 3455, 3460, 3464, 3464]
```

2026-11-08 3,213 → 2026-12-08 3,464（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `497ee5ced5f7` · [字段定义](../../DATASET.md)*
