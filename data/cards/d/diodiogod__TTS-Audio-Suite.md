# diodiogod/TTS-Audio-Suite

⭐ 1,318 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**给 ComfyUI 用户提供统一节点的多引擎本地 TTS 与变声套件**

作为 ComfyUI 自定义节点集，通过 24 个引擎（F5-TTS、ChatterBox、Higgs Audio、VibeVoice、RVC 等）提供统一接口的文本转语音、语音转换、ASR 转写与音频后处理，并集成 RVC 模型训练流程。SRT 字幕工作流是核心功能之一：可转写生成 SRT、从编辑后的文稿重建字幕、按纯文本估算时间轴，支持分段缓存避免重复生成。架构上将脆弱引擎隔离到独立运行时，主环境运行于 Transformers 5。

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

- 24 个引擎统一接入：TTS、语音转换、ASR、音效生成
- SRT 字幕工作流：转写、重建字幕、时间轴估算、分段级缓存
- 集成 RVC 训练工作流与 VoxCPM2 LoRA 训练加载
- 运行时隔离架构：脆弱旧引擎使用共享 legacy 运行时

## 适用场景

- 在 ComfyUI 工作流中为视频生成分角色配音并同步 SRT 字幕
- 用参考音频克隆声音做语音转换
- 本地转写音频并生成带词级时间戳的字幕

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L17: Subtitle workflows are still a core focus: the suite can transcribe to SRT, rebuild subtitles from edited transcrip

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1268 --> 1322
    line [1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1307, 1310, 1312, 1315, 1316, 1318, 1318]
```

2026-11-27 1,272 → 2026-12-26 1,318（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3ee65df67398` · [字段定义](../../DATASET.md)*
