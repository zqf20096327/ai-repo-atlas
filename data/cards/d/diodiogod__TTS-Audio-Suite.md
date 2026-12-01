# diodiogod/TTS-Audio-Suite

⭐ 1,275 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS 与语音转换扩展节点套件**

面向 ComfyUI 的自定义节点扩展，通过统一接口接入约 20 个本地 TTS/语音转换引擎（ChatterBox、F5-TTS、Higgs Audio、IndexTTS、CosyVoice3、Qwen3-TTS、RVC 等），提供文本转语音、语音克隆、声音转换、ASR 转写、音频后期处理与 RVC 模型训练工作流。SRT 字幕是核心场景：可按字幕时间轴生成配音、从编辑后文本重建字幕、对静默视频做口型检测生成时间轴。采用 Transformers 5 主环境加隔离运行时的架构以兼容旧引擎；部分引擎内存需求较高（如 DramaBox fast 模式约 24GB VRAM）。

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

- 统一接入约 20 个本地 TTS/语音转换/ASR 引擎
- SRT 字幕驱动配音与分段级缓存，仅重新生成修改片段
- 内置 RVC 模型集成训练工作流
- 静默视频口型检测生成基础 SRT 时间轴

## 适用场景

- 在 ComfyUI 中为视频生成多角色配音并保持字幕时间轴同步
- 用参考音频克隆声音做语音转换
- 训练自己的 RVC 声音模型
- 从静默视频提取基础配音时间轴

## 场景标签

`语音合成` `语音识别` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L121: * **Main environment moved forward**: the primary ComfyUI environment is now meant to run on **Transformers 5**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 19 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1238 --> 1278
    line [1249, 1250, 1251, 1253, 1241, 1263, 1261, 1262, 1264, 1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1275]
```

2026-10-29 1,249 → 2026-12-01 1,275（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `90328977a7b6` · [字段定义](../../DATASET.md)*
