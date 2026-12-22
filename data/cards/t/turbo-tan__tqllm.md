# turbo-tan/tqllm

⭐ 224 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**本地 GPU 上的 C++ LLM 推理引擎与 OpenAI 兼容服务器**

单一 C++ 程序，在自有 GPU 上运行开源大模型：覆盖 NVIDIA（CUDA）、Apple Silicon（Metal/MLX）与旧款 AMD（Vulkan）后端，内置 OpenAI 兼容 API 服务器、聊天页面和监控页。关键机制包括 TurboQuant 等量化权重格式、MoE 专家卸载到系统内存、多 GPU 层分割（--split layer）、带精确输出模式的投机解码（DFlash2/MTP），以及面向编码 agent 的启动命令。模型文件需自行或由程序下载 GGUF 等权重；V100 与 AMD 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器，内置聊天页与 /monitor 监控页
- MoE 专家可溢出到系统内存，长上下文可将旧内存移出显卡
- DFlash2 与 MTP 投机解码，提供逐字节一致的精确模式（--exact on）
- 多 GPU 层分割（--split layer）与跨机器寻址（--peer）

## 适用场景

- 在消费级显卡上本地运行大模型并提供 OpenAI 兼容接口
- 为编码 agent（Claude Code/Codex/OpenCode）接入本地模型
- 用两块 RTX 3090 运行超出单卡显存的 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run big open models fast on your own GPU.** One C++ program for NVIDIA (CUDA) and Apple Silicon (Metal): an
> L38: Then open localhost:8086 to chat, or point your app at `http://localhost:8086/v1`:
> L52: - **Serving:** OpenAI-compatible API, many users at once (`--np`), two GPUs, and one address in front of several ma

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 214 --> 225
    line [215, 217, 219, 220, 224]
```

2026-12-18 215 → 2026-12-22 224（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `619412a1c314` · [字段定义](../../DATASET.md)*
