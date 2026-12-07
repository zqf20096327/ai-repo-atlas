# diodiogod/TTS-Audio-Suite

⭐ 1,292 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**给 ComfyUI 用户提供多引擎本地 TTS 与语音转换节点**

ComfyUI 自定义节点扩展，统一接入 21 个 TTS/ASR/语音转换引擎（F5-TTS、ChatterBox、Higgs Audio、IndexTTS、Qwen3-TTS、RVC 等），提供文本转语音、语音克隆、语音转换、ASR 转写、SRT 字幕同步生成、RVC 模型训练与音频后处理。采用主环境 Transformers 5 + 隔离运行时架构以容纳依赖较旧的引擎；新增引擎通过面向 LLM 引导的指南完成。DramaBox 快速模式需约 24GB 显存。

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

- 统一接入 21 个 TTS/VC/ASR 引擎，含多语言支持
- SRT 字幕工作流：转写、按字幕时间轴生成、分段缓存
- 集成 RVC 训练工作流与 LoRA 训练节点
- 主环境 Transformers 5 与脆弱引擎隔离运行时的架构

## 适用场景

- 在 ComfyUI 工作流中做本地文字转语音与语音克隆
- 为视频生成与字幕时间轴同步的配音
- 无画面素材从静默视频生成基础字幕时间轴
- 训练自己的 RVC 声音转换模型

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L84: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1236 --> 1297
    line [1241, 1263, 1261, 1262, 1264, 1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292]
```

2026-11-07 1,241 → 2026-12-07 1,292（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a0ffcb4eb555` · [字段定义](../../DATASET.md)*
