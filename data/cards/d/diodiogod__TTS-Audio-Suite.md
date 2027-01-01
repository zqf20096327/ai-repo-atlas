# diodiogod/TTS-Audio-Suite

⭐ 1,323 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换插件，支持 24 引擎**

为 ComfyUI 提供统一节点的多引擎语音套件：集成 F5-TTS、ChatterBox、Higgs Audio 2/v3、Qwen3-TTS、CosyVoice3、IndexTTS-2、MOSS-TTS、VoxCPM2 等 24 个引擎，覆盖文本转语音、语音转换、ASR 转写、SRT 字幕生成与音效生成；含集成 RVC 训练工作流、语音设计器、分段缓存、角色/语言切换与运行时隔离架构。可选接入 Audio.cpp 运行时扩展本地模型目录，面向 ComfyUI 用户做本地语音内容生产。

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

- 24 个 TTS/ASR/VC 引擎统一节点接入，多语言支持
- SRT 字幕工作流：转写、按字幕时间轴生成、分段缓存
- 集成 RVC 模型训练与 VoxCPM2 LoRA 训练加载
- 可选 Audio.cpp 运行时提供 113 个模型家族目录

## 适用场景

- 在 ComfyUI 工作流中本地生成多语言语音与配音
- 按 SRT 字幕时间轴批量生成对轨配音
- 训练 RVC/VoxCPM2 LoRA 定制克隆音色
- 为视频生成烧录字幕与配音

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L135: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1272 --> 1327
    line [1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1307, 1310, 1312, 1315, 1316, 1318, 1319, 1323, 1323]
```

2026-12-02 1,276 → 2027-01-01 1,323（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d288cb646d36` · [字段定义](../../DATASET.md)*
