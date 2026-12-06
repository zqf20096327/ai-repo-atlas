# pongib/typhoon-asr-inference

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/pongib/typhoon-asr-inference) · [官网](https://arxiv.org/abs/2611.39339) · 个人维护

**在纯 CPU 上运行泰语 Typhoon ASR 模型的 Rust 推理引擎**

用 Rust 从零实现的推理引擎，加载 NeMo 格式的 Typhoon ASR FastConformer 检查点并在 CPU 上运行，提供命令行、HTTP/WebSocket 服务器和 Rust 库三种形态。带 Intel AMX bf16 内核与 Apple Silicon Accelerate/NEON 路径，另有逐张量对照 NeMo 的 verify 校验、Lean 4 与 TLA+ 形式化检查。模型导出是唯一需要 Python 的步骤，音频输入仅接受 16 kHz 单声道 wav（服务器端装 ffmpeg 可转任意格式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 115M 模型在 4 核 Sapphire Rapids 上单句转写约 13 ms，支持请求批处理
- 服务器提供 OpenAI 形状端点、WebSocket 流式部分结果、Prometheus 指标与 API key
- x86-64 AMX 与 Apple Silicon 加速路径启动时自动选择
- 对 TDT+CTC 检查点提供关键词增强、patch 解码与缓存感知流式

## 适用场景

- 无 GPU 的服务器上部署泰语语音转写服务
- 实时音频流的低占用转写（单流低于 1% 单核）
- 以 OpenAI 兼容端点接入现有语音转写调用方
- Isan 方言音频的转写（专用微调检查点）

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Thai speech recognition on plain CPUs.**
> L20: `typhoon-asr-inference` loads a NeMo checkpoint of the Typhoon ASR FastConformer family and runs
> L36: - **A server in the box.** HTTP with an OpenAI-shaped endpoint, WebSocket streaming with partial

## 星数曲线

```mermaid
xychart-beta
    title "pongib/typhoon-asr-inference 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b118556cf93f` · [字段定义](../../DATASET.md)*
