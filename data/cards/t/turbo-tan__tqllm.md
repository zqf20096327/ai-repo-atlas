# turbo-tan/tqllm

⭐ 225 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**在自有 GPU 上本地运行大模型推理并提供 OpenAI 兼容 API 的 C++ 引擎**

单文件 C++ LLM 推理引擎，支持 NVIDIA（CUDA）、Apple Silicon（Metal）与 AMD（Vulkan），小型稠密模型也可仅用 CPU。以自有量化权重格式与投机解码使大模型在消费级显卡上运行，超出显存的 MoE 专家放入系统内存或 NVMe。安装途径包括 macOS 安装脚本/brew、Linux pip、Docker 镜像与源码构建；自带聊天页面、监控页与多 GPU 切分。MoE 模型暂不支持原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份程序覆盖 CUDA / Metal / Vulkan，支持多 GPU 层切分与 NCCL
- 自有权重格式（TQ/TQT/FITQ/EXL3）与投机解码（DFlash2、MTP）
- OpenAI 兼容 API 与内置聊天页、监控页
- MoE 专家溢出到系统内存/NVMe，支持长上下文稀疏注意力

## 适用场景

- 在自己的消费级显卡上本地运行开源大模型
- 为应用提供 OpenAI 兼容的本地推理接口
- 在 8-24 GB 显存上加载超出显存容量的 MoE 模型
- 在 Apple Silicon 或旧款 AMD 显卡上运行 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L35: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 
> L308: - **OpenAI-compatible API** at `/v1`, many users at once (`--np`), and one address in front of several machines

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 214 --> 226
    line [215, 217, 219, 220, 224, 225]
```

2026-12-18 215 → 2026-12-23 225（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ac05974619cd` · [字段定义](../../DATASET.md)*
