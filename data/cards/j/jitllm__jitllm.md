# jitllm/jitllm

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jitllm/jitllm) · [官网](http://jitllm.org/) · 个人维护

**单二进制 LLM 推理引擎：自动适配硬件，超内存模型可分页运行**

定位为「LLM 推理的操作系统」的推理引擎，用 Go 编写，每个程序为单一自包含二进制。核心机制：加载时按本机 CPU/GPU 即时生成内核（x86/Arm 机器码、CUDA PTX、SPIR-V、Metal、AMDGPU），内存层级统一分页使大于内存的模型从磁盘按需读入，MoE 专家按页路由，层可在 CPU/GPU 间携带 KV 状态迁移。提供 server（OpenAI/Anthropic/Connect API、工具调用、连续批处理）、CLI、桌面应用与 TUI 四种形态。支持 65 个 GGUF 架构与 30 个 HuggingFace 类的权重转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载时为本机生成专用内核：CUDA PTX、Vulkan SPIR-V、Metal、x86/Arm 机器码
- 磁盘-RAM-VRAM 统一分页，超过内存的模型可运行，MoE 专家按页按需读取
- 层可在 CPU 与多 GPU 间迁移并携带 KV/循环状态，对话不中断
- server 提供 OpenAI/Anthropic API、24 族工具调用格式与 JSON schema 结构化输出

## 适用场景

- 在显存不足的机器上本地运行大模型
- 一个二进制起多模型多会话的推理服务
- 在 CPU/GPU 之间动态调整模型分布并保持对话
- 把 GGUF 或 HuggingFace 权重转换后本地部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  An operating system for LLM inference.
> L54: That's why I call it an operating system for LLM inference. It detects your CPUs
> L90: - **OpenAI, Anthropic and Connect APIs**: chat, completions, messages,

## 星数曲线

```mermaid
xychart-beta
    title "jitllm/jitllm 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 57 --> 65
    line [58, 59, 60, 61, 62, 63, 64]
```

2026-11-25 58 → 2026-12-24 64（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0f5449398efa` · [字段定义](../../DATASET.md)*
