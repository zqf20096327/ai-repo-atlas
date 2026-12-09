# diodiogod/TTS-Audio-Suite

⭐ 1,293 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**为 ComfyUI 提供多引擎本地 TTS/语音转换/ASR 的扩展套件**

作为 ComfyUI 自定义节点套件运行，通过 21 个引擎（含 F5-TTS、ChatterBox、VibeVoice、Higgs Audio、RVC 等）提供统一的文本转语音、语音转换、ASR 转录与音频编辑节点；支持 SRT 字幕驱动的时间轴合成与分段缓存、集成 RVC 训练工作流、语音设计器与角色/语言切换。架构上采用运行时隔离，主环境使用 Transformers 5，脆弱的旧引擎使用共享隔离运行时。引擎来自各自上游模型仓库，许可各异（如 DramaBox 为 LTX-2 社区许可）。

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

- 21 个引擎的统一 TTS/VC/ASR 节点与 SRT 字幕时间轴合成
- 可选 Audio.cpp 运行时接入 105 个模型家族的本地模型
- 集成模型训练（RVC、IC-LoRA）与分段级缓存
- 运行时隔离架构：Transformers 5 主环境 + 旧栈隔离运行时

## 适用场景

- 在 ComfyUI 工作流中做多引擎语音合成与语音克隆
- 按 SRT 字幕生成配音并对齐时间轴
- 训练自定义 RVC/LoRA 声音模型
- 字幕转录与语音转文字（ASR）处理

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1258 --> 1296
    line [1261, 1262, 1264, 1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293]
```

2026-11-10 1,261 → 2026-12-09 1,293（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `26b2e1708d9c` · [字段定义](../../DATASET.md)*
