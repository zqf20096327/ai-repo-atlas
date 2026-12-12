# OpenWhispr/openwhispr

⭐ 13,036 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/OpenWhispr/openwhispr) · [官网](https://openwhispr.com) · 组织维护

**隐私优先的桌面语音转文字听写应用，支持本地与云端模型**

跨平台（macOS/Windows/Linux）语音输入桌面应用：按全局热键说话，文字自动粘贴到光标处。核心机制是本地/云双轨——本地可运行 Ribbon 1、Whisper、Parakeet、Cohere Transcribe 等语音模型，音频不出设备；也可自带 API key 用云端加速。另含会议转写与说话人分离、语义搜索笔记、语音 AI 助手、公共 API 与 MCP 服务器。采用 MIT 许可，本地功能免费；云端托管有免费额度与付费档。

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

- 本地离线转写（Whisper/Parakeet/Ribbon 1 等），音频不出设备
- 全局热键听写并自动粘贴，支持听写翻译
- 会议自动检测、本地说话人分离与声纹识别
- Apple Neural Engine/Core ML 加速，本地 Whisper 支持 Metal/CUDA/Vulkan

## 适用场景

- 在任意应用中用热键语音输入文字
- 离线转写 Zoom/Teams 会议并区分说话人
- 导入音视频文件批量转写
- 不希望语音数据上云的隐私敏感用户

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12:  Privacy-first voice-to-text dictation with AI agents, meeting transcription, and notes. Cross-platform for macOS, 
> L20: OpenWhispr turns your voice into text, notes, and actions from your desktop. Press a hotkey, speak, and your words 
> L41: - **Voice dictation** — global hotkey to dictate into any app with automatic pasting

## 星数曲线

```mermaid
xychart-beta
    title "OpenWhispr/openwhispr 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 11353 --> 13189
    line [11506, 11559, 11619, 11701, 11761, 11840, 11890, 11940, 11986, 12032, 12116, 12215, 12273, 12328, 12364, 12415, 12474, 12539, 12592, 12639, 12683, 12709, 12756, 12943, 13036]
```

2026-11-13 11,506 → 2026-12-12 13,036（+1,530）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `98138e5b35ed` · [字段定义](../../DATASET.md)*
