# turbo-tan/tqllm

⭐ 226 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**在自有 GPU 上本地运行大模型的 C++ 推理引擎**

单程序 C++ LLM 推理引擎，覆盖 NVIDIA（CUDA）、Apple Silicon（Metal）与 AMD（Vulkan）及 CPU-only 路径，提供 OpenAI 兼容 API、聊天页面与监控。通过自有量化权重格式（TQ 系列、FITQ、EXL3）、投机解码（DFlash2/MTP）、QSA 稀疏注意力和把 MoE 专家溢出到系统内存/NVMe 的机制，在消费级显卡上运行大模型并支持多卡分层切分。可通过安装脚本、Homebrew、pip、Docker 镜像或源码编译获取；MoE 模型暂不支持原生 Windows。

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

- 一套 C++ 程序覆盖 CUDA/Metal/Vulkan/CPU 多后端
- 自有量化权重格式（TQ3_4S、TQ_XS..TQ_L、FITQ、EXL3）与 DFlash2/MTP 投机解码
- MoE 专家溢出到系统 RAM 与 NVMe，使大模型可在小显存卡上运行
- OpenAI 兼容 API 服务、聊天页面与多 GPU 分层切分

## 适用场景

- 在自己的 RTX/Mac/AMD 显卡上本地部署开源大模型
- 用 OpenAI 兼容接口给本地应用接入自托管 LLM
- 在 8-24 GB 显存卡上运行大参数 MoE 模型
- 处理 100K+ token 的超长上下文文档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L38: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 214 --> 227
    line [215, 217, 219, 220, 224, 225, 226]
```

2026-12-18 215 → 2026-12-24 226（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `75fb4c9620c0` · [字段定义](../../DATASET.md)*
