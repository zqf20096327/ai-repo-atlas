# QwenAudio/Fun-ASR

⭐ 1,635 · C · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**给开发者与集成方提供的端到端多语言语音识别模型库**

Fun-ASR 是通义实验室的端到端语音识别模型家族：Fun-ASR-Nano（800M，中英日及 7 大方言、26 地区口音）与 Fun-ASR-MLT-Nano（800M，31 种语言）。推理路径包括 Hugging Face Transformers 原生加载、FunASR 工具包、vLLM 批量/流式/WebSocket 服务，以及 llama.cpp/GGUF 的无 Python CPU 部署（Linux/macOS/Windows）。能力标注含远场高噪识别、歌词识别、原生 token 时间戳；说话人分离需组合 fsmn-vad 与 cam++ 模型实现，checkpoint 本身不输出说话人标签。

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

- Fun-ASR-Nano 支持中英日与 7 大方言、26 地区口音；MLT 检查点支持 31 种语言
- Transformers 原生支持，无需 toolkit 或远程代码即可转录
- 三条部署路径：Transformers/FunASR、vLLM（批量/流式/WebSocket）、llama.cpp GGUF CPU 推理
- 原生 token 时间戳输出

## 适用场景

- 会议录音、车载或工业场景的远场高噪语音转写
- 为含方言口音的中文音频生成字幕与时间戳
- 通过 vLLM WebSocket 服务部署实时字幕 API
- 无 GPU、无 Python 环境下用 GGUF 离线转录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of end-to-end speech recognition models from Tongyi Lab. Checkpoint capabilities are distinct: F
> L40: # Native Transformers quickstart
> L104: ### Run on CPU / edge — llama.cpp / GGUF (no GPU, no Python)

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1609 --> 1637
    line [1612, 1611, 1612, 1613, 1614, 1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635]
```

2026-11-18 1,612 → 2026-12-17 1,635（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0037d50b0e33` · [字段定义](../../DATASET.md)*
