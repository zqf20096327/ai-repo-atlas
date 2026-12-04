# diodiogod/TTS-Audio-Suite

⭐ 1,284 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地 TTS 与语音转换节点扩展**

面向 ComfyUI 的统一语音扩展：集成 21 个引擎（F5-TTS、ChatterBox、Higgs Audio、IndexTTS、CosyVoice3、RVC 等），提供文本转语音、语音转换、ASR 转写、SRT 字幕时间轴构建、RVC 训练与音频后处理节点。采用运行时隔离架构，主环境运行 Transformers 5，脆弱旧引擎使用共享旧版运行时。模型体积从 152MB 到 18GB 不等，需用户下载；DramaBox 快速模式约需 24GB VRAM，其模型采用 LTX-2 Community License。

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

- 21 个引擎的统一接入：TTS、语音转换、ASR、音效生成
- SRT 工作流：从字幕生成语音、从编辑后文稿重建字幕、段级缓存
- 运行时隔离架构：Transformers 5 主环境 + 旧引擎隔离运行时
- 集成 RVC 模型训练工作流与 DramaBox LoRA 训练节点

## 适用场景

- 在 ComfyUI 中用本地模型生成配音与克隆语音
- 为视频制作用于配音的 SRT 字幕时间轴
- 训练自己的 RVC 音色转换模型
- 从静默视频提取口型时间轴生成基础字幕

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L84: - 🎤 **Multi-Engine TTS**

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1237 --> 1288
    line [1251, 1253, 1241, 1263, 1261, 1262, 1264, 1265, 1266, 1268, 1269, 1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284]
```

2026-11-01 1,251 → 2026-12-04 1,284（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b6d684ee7c0e` · [字段定义](../../DATASET.md)*
