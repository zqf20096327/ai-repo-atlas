# dialectmaterial/extensa

⭐ 249 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**在 8GB 消费级 GPU 上以交互速度运行 35B MoE 大模型的推理引擎**

Extensa 是用 C++20 与 CUDA 从零编写的本地 LLM 推理引擎，面向 8GB 及以上的消费级 NVIDIA GPU（Pascal 到 Blackwell），无 Python 运行时、无权重转换，直接读取 Hugging Face safetensors。它将 GPU、系统内存、CPU 核与 NVMe SSD 协调为单条流水线，支持最高 1M 原生上下文、弹性 INT4/INT8 KV 缓存与 NVMe 前缀缓存、闲置时释放全部显存。内置 OpenAI 与 Anthropic 兼容的服务器，支持流式工具调用与结构化 JSON 输出。构建需 CUDA Toolkit、g++、ninja 等工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件原生二进制，直接读取原始 safetensors，无需 Python 与权重转换
- 1M 原生上下文，支持弹性 KV 缓存与 NVMe 冷页溢出
- OpenAI + Anthropic 兼容服务器，流式工具调用与 json_schema 输出
- 闲置时通过 cudaDeviceReset 释放全部显存并保持 /health 响应

## 适用场景

- 在 8GB 显存的笔记本 GPU 上本地运行 35B 级 MoE 模型
- 为本地模型提供 OpenAI/Anthropic 兼容 API 供工具接入
- 需要超长上下文（数十万 token）的本地推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Extensa** is a C++20 and CUDA inference engine built from scratch for everyday 8 GB+ consumer GPUs (from Pascal G
> L22: Most high-speed LLM engines assume a 24–128 GB datacenter card. Extensa is engineered to live smoothly on the lapto
> L46: - **Linux x86_64** or **Windows 10/11 x64 (native MSVC + Ninja + IOCP)** with an **NVIDIA GPU** from **Blackwell (`

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 272
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249]
```

2026-12-07 16 → 2026-12-22 249（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a80852504a8e` · [字段定义](../../DATASET.md)*
