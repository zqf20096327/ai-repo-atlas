# diodiogod/TTS-Audio-Suite

⭐ 1,298 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS/语音转换/字幕合成节点套件**

面向 ComfyUI 的通用多引擎 TTS 扩展，由 ChatterBox Voice 项目演化而来，统一接入 21 个本地引擎（F5-TTS、ChatterBox、Higgs Audio、IndexTTS、CosyVoice3、Qwen3-TTS、MOSS-TTS 等），提供文本转语音、语音转换、ASR 转写、SRT 字幕对齐生成、RVC 模型训练与音频后处理节点；可选 Audio.cpp 引擎接入 GGUF 本地模型目录。架构采用 Transformers 5 主环境加隔离运行时以容纳旧栈引擎；部分引擎有显存与语言范围限制。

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

- 统一节点接入 21 个本地 TTS/ASR/VC 引擎
- SRT 字幕工作流：转写生成 SRT、按编辑稿重建、智能分段时间与缓存
- 集成 RVC 训练工作流与 Voice Designer 声音设计
- Transformers 5 主环境 + 隔离运行时容纳脆弱引擎

## 适用场景

- 在 ComfyUI 工作流中用本地模型批量生成多语言语音
- 为视频生成与字幕时间轴同步的配音 SRT
- 用参考音频做声音克隆与语音转换
- 训练自己的 RVC 声音转换模型

## 场景标签

`语音合成` `语音识别` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L108: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 19 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 1262 --> 1301
    line [1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1298]
```

2026-11-14 1,265 → 2026-12-13 1,298（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `be33f090fd0e` · [字段定义](../../DATASET.md)*
