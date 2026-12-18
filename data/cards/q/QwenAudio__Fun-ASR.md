# QwenAudio/Fun-ASR

⭐ 1,636 · C · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**端到端语音识别模型家族：转写中英日及31语言音频**

来自通义实验室的端到端语音识别模型库，包含 Fun-ASR-Nano（800M，中英日、7 种方言与 26 种口音）与 Fun-ASR-MLT-Nano（800M，31 种语言）两个检查点。提供四条使用路径：Transformers 原生推理、FunASR 工具包推理、vLLM 高吞吐批量/流式/WebSocket 服务、llama.cpp GGUF CPU 离线运行。说话人分离需组合 fsmn-vad 与 cam++ 模型，检查点本身不输出说话人标签；支持 token 时间戳与微调文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fun-ASR-Nano 支持中文 7 大方言与 26 种区域口音，含歌词与说唱识别
- 原生集成 vLLM：离线批量、流式 SDK、WebSocket 实时服务三种模式
- llama.cpp / GGUF 包可在 Linux/macOS/Windows 无 GPU 无 Python 环境 CPU 运行
- Transformers 5.17.0 原生加载，无需 toolkit 安装或远程代码

## 适用场景

- 把会议、车载、工业现场等远场高噪声录音转写成文字
- 为视频或手机录音生成字幕（SRT/WebVTT/JSON）
- 批量离线转写或搭建实时字幕 WebSocket 服务
- 在无 GPU 的边缘设备上离线运行语音识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of end-to-end speech recognition models from Tongyi Lab. Checkpoint capabilities are distinct: F
> L58: # Core Features 🎯
> L105: ### Run on CPU / edge — llama.cpp / GGUF (no GPU, no Python)

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1609 --> 1638
    line [1611, 1612, 1613, 1614, 1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636]
```

2026-11-19 1,611 → 2026-12-18 1,636（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8dbbcdd2a49a` · [字段定义](../../DATASET.md)*
