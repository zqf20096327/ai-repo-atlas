# diodiogod/TTS-Audio-Suite

⭐ 1,318 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换扩展节点套件**

面向 ComfyUI 用户的本地文字转语音扩展，整合 24 个 TTS/ASR/语音转换引擎（ChatterBox、F5-TTS、Higgs Audio、MOSS-TTS、RVC 等），提供统一 TTS 文本、SRT 字幕语音、ASR 转写、语音转换与 RVC 模型训练节点。支持可选的 Audio.cpp 运行时接入 GGUF 本地模型，SRT 工作流含分段缓存与智能时间轴调整；架构上采用 Transformers 5 主环境加隔离旧栈运行时的方式管理引擎依赖。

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

- 统一节点接入 24 个 TTS/ASR/VC 引擎，含语言矩阵与特性对比
- SRT 字幕语音：转写、按时间轴合成、分段缓存、smart_natural 时间模式
- 集成 RVC 实时语音转换与训练工作流
- 可选 Audio.cpp 引擎：113 模型族、406 个 GGUF 包用于 TTS/ASR/VC

## 适用场景

- 在 ComfyUI 中用本地模型批量生成多语言语音
- 为视频生成与字幕时间轴同步的配音 SRT
- 克隆音色并做多说话人对话音频
- 训练并加载 RVC/VoxCPM2 LoRA 模型

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L111: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1268 --> 1322
    line [1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1307, 1310, 1312, 1315, 1316, 1318]
```

2026-11-26 1,272 → 2026-12-25 1,318（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba049d4bfeaf` · [字段定义](../../DATASET.md)*
