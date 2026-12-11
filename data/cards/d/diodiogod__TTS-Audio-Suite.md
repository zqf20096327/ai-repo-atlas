# diodiogod/TTS-Audio-Suite

⭐ 1,296 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换节点套件，含 SRT 字幕工作流**

为 ComfyUI 提供统一节点的多引擎扩展，源自 ChatterBox Voice 项目：集成 21 个引擎（F5-TTS、ChatterBox、Higgs Audio 2/v3、IndexTTS-2、CosyVoice3、Qwen3-TTS、DramaBox、RVC 等），覆盖文本转语音、语音转换、ASR 转写、音效生成、音频后处理与 RVC 模型训练。SRT 字幕是核心场景：可转写生成 SRT、从编辑后文稿重建字幕、按字幕时间轴生成语音并提供分段缓存。采用运行时隔离架构，主环境运行 Transformers 5，脆弱旧引擎使用隔离运行时；可选接入 Audio.cpp 引擎扩展本地模型目录。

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

- 21 个引擎统一接入：TTS、语音转换、ASR、音效生成
- SRT 字幕工作流：转写、重建、时间轴对齐与分段级缓存
- 集成 RVC 训练工作流与统一模型训练节点
- 运行时隔离架构：主环境 Transformers 5，旧引擎隔离运行时

## 适用场景

- 在 ComfyUI 工作流中生成多语言语音和配音
- 按 SRT 字幕时间轴批量生成配音并只重生成修改的分段
- 训练 RVC 语音转换模型
- 从音频转写生成带词级时间戳的 SRT 字幕

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L17: Subtitle workflows are still a core focus: the suite can transcribe to SRT, rebuild subtitles from edited transcrip

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1261 --> 1299
    line [1264, 1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1296]
```

2026-11-12 1,264 → 2026-12-11 1,296（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `2ecbdeba37fc` · [字段定义](../../DATASET.md)*
