# OpenWhispr/openwhispr

⭐ 12,709 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/OpenWhispr/openwhispr) · [官网](https://openwhispr.com) · 组织维护

**跨平台语音转文字桌面应用：本地/云端听写与会议转写**

Electron 桌面应用，按全局热键说话即在光标处粘贴文字，支持听写翻译、会议自动检测与说话人分离、笔记语义搜索、音频文件导入转写。转录可选本地模型（Whisper/Parakeet 等，音频不出设备）或云服务（自带 API key）。核心功能本地可用且无账号无字数限制；官方云服务提供 2,000 词/周免费额度，更多功能需付费订阅。提供 macOS/Windows/Linux 安装包及移动端应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线转录（Whisper、Parakeet、Cohere、Orukeet），音频不离开设备
- 内置语音助手可接入 GPT-5、Claude、Gemini、Groq、OpenRouter 或本地模型
- 会议自动检测 Zoom/Teams/FaceTime，本地说话人分离与声纹识别
- 本地 Whisper 支持 Metal、CUDA、Vulkan (AMD/Intel) GPU 加速

## 适用场景

- 按热键在任意应用中语音输入文字
- 录制并转写线上会议并区分说话人
- 导入音视频文件或 YouTube 链接批量转写
- 在离线/隐私敏感环境下做语音转文字

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12:  Privacy-first voice-to-text dictation with AI agents, meeting transcription, and notes. Cross-platform for macOS, 
> L20: OpenWhispr turns your voice into text, notes, and actions from your desktop. Press a hotkey, speak, and your words 
> L50: - **Local or cloud — your choice** — all core features (transcription, AI reasoning, speaker diarization, semantic 

## 星数曲线

```mermaid
xychart-beta
    title "OpenWhispr/openwhispr 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10835 --> 12879
    line [11005, 11200, 11314, 11428, 11506, 11559, 11619, 11701, 11761, 11840, 11890, 11940, 11986, 12032, 12116, 12215, 12273, 12328, 12364, 12415, 12474, 12539, 12592, 12639, 12683, 12709, 12709]
```

2026-11-08 11,005 → 2026-12-08 12,709（+1,704）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cae453e0a53d` · [字段定义](../../DATASET.md)*
