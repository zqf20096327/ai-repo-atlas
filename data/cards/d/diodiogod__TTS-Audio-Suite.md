# diodiogod/TTS-Audio-Suite

⭐ 1,305 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换节点套件**

为 ComfyUI 提供统一节点的多引擎扩展，源自 ChatterBox Voice 项目。集成 22 个引擎（ChatterBox、F5-TTS、Higgs Audio 2/3、IndexTTS-2、CosyVoice3、Qwen3-TTS、MOSS-TTS、RVC 等），功能覆盖文本转语音、语音转换、ASR 转录、SRT 字幕时间轴生成与分段缓存、RVC 模型训练及音频后处理。主环境基于 Transformers 5，脆弱旧引擎走隔离运行时；Audio.cpp 运行时为可选安装，提供 105 个模型家族的本地模型目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个引擎统一节点接入，覆盖 TTS/VC/ASR/音效任务
- SRT 字幕工作流：转写、时间轴对齐与分段级缓存
- Transformers 5 主环境 + 旧引擎隔离运行时架构
- 可选 Audio.cpp 运行时提供 105 个本地模型家族（GGUF）

## 适用场景

- 在 ComfyUI 工作流中生成多语言配音
- 按 SRT 字幕时间轴批量生成并同步语音
- 训练 RVC 模型并做语音转换
- 为视频项目转写并重建字幕时间轴

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L109: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1265 --> 1307
    line [1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303]
```

2026-11-18 1,268 → 2026-12-17 1,303（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `4dfa2da36268` · [字段定义](../../DATASET.md)*
