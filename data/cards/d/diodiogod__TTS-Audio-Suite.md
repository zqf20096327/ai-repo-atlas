# diodiogod/TTS-Audio-Suite

⭐ 1,315 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/diodiogod/TTS-Audio-Suite) · 个人维护

**ComfyUI 多引擎本地语音合成与变声节点套件**

面向 ComfyUI 用户的语音生成扩展：统一节点接入 24 个本地 TTS/ASR/VC 引擎（ChatterBox、F5-TTS、Higgs Audio、Qwen3-TTS、VoxCPM2、RVC 等），提供文本转语音、SRT 字幕驱动配音、ASR 转写、变声转换、语音设计与 RVC 模型训练。采用运行时隔离架构，主环境基于 Transformers 5，脆弱旧引擎使用共享 legacy 运行时；另可选接入 Audio.cpp 引擎目录（105 个模型家族）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一节点接入 24 个本地 TTS/ASR/VC 引擎
- SRT 字幕驱动 TTS：smart_natural 时序模式与分段级缓存
- 集成 RVC 训练流程与 VoxCPM2 LoRA 训练/加载
- 运行时隔离架构：Transformers 5 主环境 + legacy 隔离运行时

## 适用场景

- 在 ComfyUI 工作流中按 SRT 字幕时间轴批量生成配音
- 用参考音频克隆说话人并做多语言语音合成
- 为视频/播客转写并重建带时间轴的字幕
- 训练 RVC 变声模型并集成到工作流

## 场景标签

`语音合成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L11: *Universal multi-engine TTS extension for ComfyUI - evolved from the original ChatterBox Voice project.*
> L15: A comprehensive ComfyUI extension providing unified Text-to-Speech, Voice Conversion, Audio Editing, and integrated
> L17: Subtitle workflows are still a core focus: the suite can transcribe to SRT, rebuild subtitles from edited transcrip

## 星数曲线

```mermaid
xychart-beta
    title "diodiogod/TTS-Audio-Suite 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1266 --> 1319
    line [1270, 1271, 1272, 1273, 1275, 1276, 1280, 1284, 1286, 1290, 1292, 1293, 1296, 1298, 1301, 1302, 1304, 1303, 1305, 1307, 1310, 1312, 1315]
```

2026-11-24 1,270 → 2026-12-23 1,315（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `abf7528f37d2` · [字段定义](../../DATASET.md)*
