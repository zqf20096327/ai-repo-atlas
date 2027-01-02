# jitllm/jitllm

⭐ 64 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jitllm/jitllm) · [官网](http://jitllm.org/) · 个人维护

**面向本地硬件的 LLM 推理引擎：JIT 内核加分页让超大模型也能跑**

自称 LLM 推理的操作系统：加载时按本机 CPU/GPU 生成 JIT 内核（x86/Arm 机器码、PTX、SPIR-V、Metal），以分页层次统一磁盘/RAM/VRAM，使超过内存的模型从磁盘按需读取；支持会话中在设备间迁移层并携带 KV 状态。提供单二进制的服务器（OpenAI/Anthropic 兼容 API、连续批处理、控制面）、CLI、TUI 与桌面应用；读取 GGUF 与 Hugging Face safetensors 权重并转换为 .jlm。安装覆盖 macOS/Windows/Linux，提供 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按机器即时生成内核：CUDA PTX、Vulkan SPIR-V、Metal、CPU 指令集，无厂商数学库
- 磁盘-RAM-VRAM 分页机制，MoE 每 expert 独立分页，超出内存的模型可运行
- 服务器暴露 OpenAI/Anthropic 兼容 API，24 个家族的工具调用格式与 JSON schema 结构化输出
- 会话中途在 CPU/GPU 间迁移模型块并保留 KV 历史与对话状态

## 适用场景

- 在显存不足的机器上运行大参数量模型
- 搭建本地 OpenAI 兼容 API 服务
- 管理 GGUF/HF 权重的转换与按名加载
- 用 TUI 观察并调整模型块在 CPU/GPU 间的放置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  An operating system for LLM inference.
> L51: it's running on. jitllm brings those ideas together to make inference faster,
> L55: and GPUs, generates optimized kernels, and orchestrates model placement at

## 星数曲线

```mermaid
xychart-beta
    title "jitllm/jitllm 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-22", "2026-12-24", "2027-01-02"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 64]
```

2026-12-04 60 → 2027-01-02 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d388e5a035dc` · [字段定义](../../DATASET.md)*
