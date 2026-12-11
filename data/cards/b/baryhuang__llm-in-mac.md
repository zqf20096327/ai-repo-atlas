# baryhuang/llm-in-mac

⭐ 30 · C · MIT · 推送 2026-12-08 · [GitHub](https://github.com/baryhuang/llm-in-mac) · 个人维护

**在 Apple Silicon Mac 上以纯 C/Metal 原生运行文本、语音、视频模型**

为 Apple Silicon 编写的多套模型推理运行时，推理路径不含 Python/PyTorch/MLX。每个模型有专属 C 运行时：固定计算图、内存映射权重、按模型定制的 Metal 内核。覆盖 Qwen3.8-27B 文本生成（终端聊天与 OpenAI 兼容 API）、MiniMax-H3 文/图生视频（含 ComfyUI 节点）、Whisper 与 Qwen3-ASR 转写 API、说话人分离。权重不含在内，需经 Hugging Face 下载；语音模型要求 macOS 26（Metal 4），视频模型权重约 46 GB。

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

- 每个模型一个手写 C/Metal 运行时，无通用图执行器
- Qwen3.8-27B 提供 OpenAI 兼容本地 API 及驱动编码代理的工具
- Whisper/Qwen3-ASR 提供 OpenAI 风格转写 API，含词级时间戳与说话人标签
- 打包器对权重做 SHA-256 校验，运行时内存映射不可变镜像

## 适用场景

- 在 Mac 上离线运行本地大模型聊天与转写服务
- 用本地模型驱动 Codex/opencode 等编码代理
- 从文本或图片离线生成带音频的视频片段
- 对录音做说话人分离并输出 JSON 区间

## 场景标签

`语音识别` `推理引擎` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Run text, speech, and video models natively on your Mac. Pure C and Metal. No Python, PyTorch, or MLX in the infer
> L5: Each model gets its own hand-written runtime: a fixed graph, memory-mapped weights, and Metal compute kernels shaped

## 星数曲线

```mermaid
xychart-beta
    title "baryhuang/llm-in-mac 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-06 29 → 2026-12-11 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9a53eeb9dff0` · [字段定义](../../DATASET.md)*
