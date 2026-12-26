# turbo-tan/tqllm

⭐ 227 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**多平台 GPU 本地 LLM 推理引擎与 OpenAI 兼容服务器**

单个 C++ 程序的本地 LLM 推理引擎，支持 NVIDIA CUDA、Apple Silicon Metal 与 AMD Vulkan，小模型也可 CPU 运行。自带 TQ 系列量化权重格式、投机解码（DFlash2/MTP）、QSA 稀疏注意力与压缩 K/V，支持长上下文、多 GPU 层拆分，MoE 专家可溢出到系统内存或 NVMe。提供 OpenAI 兼容 API、聊天页面与监控页。通过 brew/pip/Docker/源码安装，MoE 模型暂不支持原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 C++ 程序覆盖 CUDA/Metal/Vulkan/CPU 多后端与多 GPU
- 自研量化格式（TQ/FITQ/EXL3）与精确模式投机解码
- MoE 专家溢出到系统 RAM 或 NVMe，可在小显存卡上运行大 MoE 模型
- OpenAI 兼容 API 与内置聊天/监控页面

## 适用场景

- 在自己消费级 GPU 上本地运行开源大模型并提供 API 服务
- 用有限显存运行超出显存容量的 MoE 大模型
- 在 Mac/Windows/Linux 多平台部署本地推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L37: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L38: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 214 --> 228
    line [215, 217, 219, 220, 224, 225, 226, 227, 227]
```

2026-12-18 215 → 2026-12-26 227（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `32aaca03a3aa` · [字段定义](../../DATASET.md)*
