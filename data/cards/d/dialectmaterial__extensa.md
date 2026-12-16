# dialectmaterial/extensa

⭐ 227 · C++ · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**面向 8GB+ 消费级 GPU 的 C++/CUDA 本地 LLM 推理引擎**

Extensa 是一个从零构建的 C++20/CUDA 推理引擎，目标是在 8GB 级笔记本 GPU 上以交互速度运行超过显存容量的大模型（如 35B MoE 权重）。机制上通过三层内存层级（VRAM+锁定主内存+NVMe io_uring 流式读取）协调 GPU、系统内存、CPU 核与 SSD，直接读取 Hugging Face safetensors 原始分片，无需 Python 运行时与权重转换。内置 OpenAI 兼容服务器、工具调用、结构化 JSON 输出与空闲休眠（释放全部显存）。限制：目前仅支持 Linux x86_64 与 NVIDIA Blackwell GPU（30xx/40xx 为实验性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取原始 safetensors 分片，无 Python 运行时、无权重转换，构建为单个原生二进制
- 三级内存层级：VRAM + 锁定主机内存 + NVMe io_uring，支持按需分页 KV 与 Radix 前缀缓存
- OpenAI 兼容服务器（SSE 流式、tool calling、json_schema 输出）与空闲休眠（cudaDeviceReset 释放显存）
- DFlash2 推测解码与后缀自动机匹配加速逐字代码编辑

## 适用场景

- 在 8GB 显存的笔记本 GPU 上本地运行 35B 级 MoE 模型
- 为 OpenAI 兼容客户端提供本地推理后端
- 长上下文（128K）本地聊天与代码编辑场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Extensa** is a C++20 and CUDA inference engine built from scratch for everyday 8 GB+ consumer GPUs, with no Pytho
> L28: - **Drop-in OpenAI-compatible server + Tool Calling & Structured JSON Outputs:** Streaming SSE `/v1/chat/completion

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 248
    line [16, 136, 188, 199, 206, 213, 223, 227]
```

2026-12-07 16 → 2026-12-16 227（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e1dca22376eb` · [字段定义](../../DATASET.md)*
