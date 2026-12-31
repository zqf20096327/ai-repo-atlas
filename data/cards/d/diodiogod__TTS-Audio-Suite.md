# diodiogod/TTS-Audio-Suite

⭐ 1,323 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换扩展：24 引擎统一节点**

面向 ComfyUI 用户的本地语音扩展：将 24 个 TTS/ASR/VC 引擎（F5-TTS、ChatterBox、Higgs Audio、Qwen3-TTS、RVC 等）接入统一的 TTS Text、SRT、转写与变声节点，支持多语言、SRT 字幕时序同步、分段缓存、角色与语言切换、RVC 训练及音频后处理。可选接入 Audio.cpp 运行时以访问 GGUF 本地模型。采用运行时隔离架构，主环境基于 Transformers 5。部分引擎体积达数 GB 至数十 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个引擎统一接入 ComfyUI 节点（TTS、ASR 转写、语音转换、RVC 训练）
- SRT 字幕工作流：转写生成 SRT、按字幕时序合成语音、分段级缓存
- 可选 Audio.cpp 引擎访问 113 个模型家族的 GGUF 本地模型
- Voice Designer 声音设计与角色/语言切换

## 适用场景

- 在 ComfyUI 工作流中本地生成多语言语音
- 为视频生成与字幕时序同步的配音
- 克隆声音并进行语音转换
- 训练 RVC 模型

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L127: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1271 --> 1327
    line [1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1307, 1310, 1312, 1315, 1316, 1318, 1319, 1323]
```

2026-12-01 1,275 → 2026-12-31 1,323（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3842e9d58e5` · [字段定义](../../DATASET.md)*
