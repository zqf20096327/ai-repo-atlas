# MbBrainz/ttslab

⭐ 57 · TypeScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/MbBrainz/ttslab) · [官网](https://ttslab.dev) · 个人维护

**在浏览器本地测试 TTS/STT 模型的 Web 应用**

TTSLab 是一个基于 Next.js 的 Web 应用，用户可在浏览器中运行并对比 28 个 TTS、STT 及语音 agent LLM 模型，推理全部经 WebGPU 或 WASM 在本地设备完成，文本与音频不上传服务器。支持模型目录浏览搜索、并排对比、权重本地缓存，以及 Qwen3.5 三档本地 LLM（含 CPU-only WASM 层）。提供模型目录、平台限制报告、外部基准表与 FAQ 页面。需 Chrome/Edge 113+ 支持 WebGPU 的浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内推理：模型经 WebGPU 或 WASM 完全在本地设备运行
- 收录 28 个模型（TTS、STT、语音 agent LLM）可浏览、搜索与投票
- Qwen3.5 三档本地 LLM，含无需 GPU 的 CPU-only WASM 层
- 模型权重首次下载后本地缓存

## 适用场景

- 在本地浏览器中试用不同 TTS/STT 模型的效果
- 并排对比多个语音模型的输出
- 离线环境下（无 GPU）通过 WASM 层运行小型模型

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Test TTS & STT models in your browser. No server. No data collection. Powered by WebGPU.
> L15: - **Model directory** — browse, search, and upvote 28 models (TTS, STT, and a voice-agent LLM)

## 星数曲线

```mermaid
xychart-beta
    title "MbBrainz/ttslab 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-30"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 54, 56, 57, 57]
```

2026-10-28 54 → 2026-11-30 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c506eb196a0e` · [字段定义](../../DATASET.md)*
