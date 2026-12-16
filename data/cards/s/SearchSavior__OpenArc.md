# SearchSavior/OpenArc

⭐ 556 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/SearchSavior/OpenArc) · [官网](https://searchsavior.github.io/OpenArc/) · 组织维护

**面向 Intel 设备的推理引擎，OpenAI 端点托管多类模型**

基于 OpenVINO 的推理引擎，在同一服务器上同时托管 LLM、VLM、Whisper 语音识别、Kokoro/Qwen 语音合成与识别、embedding、reranker 及图像生成模型，并通过 OpenAI 兼容端点对外提供。功能包括多引擎异步架构、模型并发加载与推理、投机解码、流式取消、多 GPU 流水线并行、CPU offload 与 HETERO 混合设备、NPU 支持。处于活跃开发状态，当前需要 OpenVINO nightly wheel 运行最新模型。提供 Linux/Windows/Docker 快速启动路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容端点覆盖 chat/completions、音频转录/合成、embeddings、rerank、图像生成
- 同一服务器同时托管语音识别、语音合成与 LLM
- 多 GPU 流水线并行、CPU offload 与 HETERO 混合设备、NPU 支持
- 每个请求输出 load_time/ttft/tpot/吞吐等指标并写入 sqlite

## 适用场景

- 在 Intel CPU/GPU/NPU 设备上本地私有部署多模态模型服务
- 用一个服务同时提供文本、语音与向量接口给应用调用
- 搭建 OpenAI 接口格式的本地推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **OpenArc** is an inference engine for Intel devices.
> L20: Serve LLMs, VLMs, Whisper, Kokoro-TTS, Qwen-TTS, Qwen-ASR, embedding, reranker, and image generation models over Op
> L48:  - OpenAI compatible endpoints:

## 星数曲线

```mermaid
xychart-beta
    title "SearchSavior/OpenArc 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 548 --> 557
    line [549, 551, 552, 553, 554, 555, 556, 555, 556, 556]
```

2026-11-17 549 → 2026-12-16 556（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7588422edf19` · [字段定义](../../DATASET.md)*
