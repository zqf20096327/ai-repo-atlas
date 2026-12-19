# baryhuang/llm-in-mac

⭐ 30 · C · MIT · 推送 2026-12-08 · [GitHub](https://github.com/baryhuang/llm-in-mac) · 个人维护

**在 Apple Silicon 上以纯 C/Metal 原生运行文本、语音、视频模型**

为每个模型提供手写推理运行时：固定计算图、内存映射权重、按模型形状定制的 Metal 内核，推理路径不含 Python/PyTorch/MLX。支持 Qwen3.8-27B 对话（OpenAI 兼容 API）、MiniMax-H3 文/图生视频、Whisper 与 Qwen3-ASR 转写及说话人分离（pyannote 管线的 C/Metal 移植）。需 Apple Silicon Mac，权重单独下载并校验 SHA-256；语音模型需 macOS 26（Metal 4），部分模型需完整 Xcode 离线编译 Metal shader。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型独立运行时，无通用图执行器，推理纯 C/Metal
- Qwen3.8/Whisper/ASR 提供 OpenAI 兼容 API 端点
- 说话人分离与转写一体化，输出带说话人标签的 JSON
- 离线打包权重并逐文件 SHA-256 校验

## 适用场景

- 在 Mac 上本地跑通对话、转写、说话人分离
- 用本地模型驱动 Codex/OpenCode 等编码代理
- 批量音频转写并标注说话人（附三台 Mac 速度表）
- 文本或图像生成带音频的视频短片

## 场景标签

`语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Run text, speech, and video models natively on your Mac. Pure C and Metal. No Python, PyTorch, or MLX in the infer
> L5: Each model gets its own hand-written runtime: a fixed graph, memory-mapped weights, and Metal compute kernels shaped
> L273: |One runtime per model|Layer counts, tensor shapes, and buffer lifetimes are compile-time constants. There is no g

## 星数曲线

```mermaid
xychart-beta
    title "baryhuang/llm-in-mac 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-06 29 → 2026-12-19 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `671f6133a252` · [字段定义](../../DATASET.md)*
