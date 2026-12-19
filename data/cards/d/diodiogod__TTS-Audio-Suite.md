# diodiogod/TTS-Audio-Suite

⭐ 1,305 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换节点套件**

以 ComfyUI 自定义节点形式提供的统一语音套件，聚合 24 个引擎实现文本转语音、语音转换、ASR 转写、音频编辑与 RVC 模型训练；支持 SRT 字幕驱动的配音工作流（分段缓存、时间轴对齐）、角色/语言切换与逐段参数控制。可选接入 Audio.cpp 运行时以加载 GGUF 本地模型。架构上采用 Transformers 5 主环境加旧栈隔离运行时，面向使用 ComfyUI 做语音生成与视频配音的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一节点接入 24 个 TTS/ASR/VC 引擎（F5-TTS、ChatterBox、Higgs Audio、Qwen3-TTS、RVC 等）
- SRT 字幕驱动配音：转写、按编辑稿重建字幕、smart_natural 时间轴与分段级缓存
- 内置 RVC 模型训练工作流与 Voice Designer 声音设计
- 可选 Audio.cpp 多引擎：105 个模型家族、368 个 GGUF 包

## 适用场景

- 在 ComfyUI 里用本地引擎批量生成配音
- 按 SRT 字幕给视频做多角色配音并保持时间轴同步
- 克隆声音并训练 RVC / LoRA 模型
- 把语音或音频转写为带时间戳的 SRT

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L116: - ✏️ **ASR Transcription**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1267 --> 1308
    line [1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1305]
```

2026-11-20 1,270 → 2026-12-19 1,305（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `ca40056264d3` · [字段定义](../../DATASET.md)*
