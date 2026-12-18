# dialectmaterial/extensa

⭐ 234 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**面向 8GB 消费级 GPU 的 C++/CUDA 本地 LLM 推理引擎**

以 C++20 与 CUDA 从零实现的推理引擎，直接读取 Hugging Face safetensors 权重，无需 Python 运行时与权重转换；将 GPU、系统内存、CPU 与 NVMe 协调为单一流水线。内置 OpenAI 与 Anthropic 兼容 API 服务、流式工具调用、结构化 JSON 输出、NVMe 前缀缓存、硬件自动配置与空闲释放显存。支持 Pascal 至 Blackwell 的 NVIDIA GPU。构建需 CUDA Toolkit、g++、ninja、liburing 等工具，目标平台为 Linux x86_64 与 Windows x64。README 全文以 8GB RTX 5060 Laptop 的自测基准数据为主要内容。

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

- C++20/CUDA 单二进制，直接读取原始 HF safetensors，无 Python 运行时与权重转换
- OpenAI + Anthropic 兼容服务端，支持流式工具调用与 json_schema 结构化输出
- 1M 弹性上下文：INT4 KV、NVMe 冷 KV 溢出与惰性前缀缓存
- --idle-sleep 释放全部 VRAM 与专家内存，/health 保持响应

## 适用场景

- 在 8GB 笔记本 GPU 上以交互速度运行 35B 级 MoE 模型
- 作为 OpenAI 兼容本地推理服务接入现有应用
- 需要超长上下文（最长 1M token）的本地推理任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Extensa** is a C++20 and CUDA inference engine built from scratch for everyday 8 GB+ consumer GPUs (from Pascal G
> L22: Most high-speed LLM engines assume a 24–128 GB datacenter card. Extensa is engineered to live smoothly on the lapto
> L28: - **Drop-in OpenAI + Anthropic-compatible server + Streaming Tool Calling & Structured JSON Outputs:** Streaming SS

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 255
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234]
```

2026-12-07 16 → 2026-12-18 234（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `203d08afaa8e` · [字段定义](../../DATASET.md)*
