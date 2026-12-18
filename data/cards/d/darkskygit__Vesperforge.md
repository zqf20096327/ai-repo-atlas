# darkskygit/Vesperforge

⭐ 5 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/darkskygit/Vesperforge) · [官网](https://vesperforge.dev) · 个人维护

**Apple 芯片原生长上下文 LLM 与图像生成推理引擎**

面向 Apple silicon 的本地推理引擎，统一内存上原生运行 MoE 与稠密语言模型、扩散图像生成和超分辨率模型。通过 brew 安装自包含的 Rust 与 Metal 二进制及 vesperforge-serve 守护进程，提供 OpenAI 兼容 API，无需 Python 环境。构建于 Apple MLX 之上并采用定制的 Metal 内核，支持共享权重批处理、推测验证、稀疏注意力与磁盘流式加载，长上下文最高达 1M token，权重支持 SafeTensors 与 GGUF 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 vesperforge-serve 守护进程，brew 一键安装且无 Python 依赖
- 支持 1M token 长上下文与多流并发推理（共享权重批处理 + 2W 推测验证）
- 加载 SafeTensors（AWQ/GPTQ/FP8/NVFP4/MXFP4）与 GGUF（v2/v3 多种量化类型）权重
- 除文本模型外还支持文生图与 Real-ESRGAN/Real-CUGAN 超分辨率

## 适用场景

- 在 Mac Studio 等统一内存设备上本地运行 MoE 大模型长文本推理
- 通过 OpenAI 兼容 API 在本地为应用提供模型服务
- 在 Apple 芯片上进行文生图与图像超分辨率处理

## 场景标签

`推理引擎` `图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Native long-context, multimodal and multi-stream inference for Apple silicon.
> L5: Vesperforge runs frontier MoE and dense language models, diffusion image
> L8: `vesperforge-serve` OpenAI-compatible daemon on your `PATH`, with no Python
> L15: Apple MLX with select Metal kernels adapted

## 星数曲线

```mermaid
xychart-beta
    title "darkskygit/Vesperforge 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-18 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `46624e54e887` · [字段定义](../../DATASET.md)*
