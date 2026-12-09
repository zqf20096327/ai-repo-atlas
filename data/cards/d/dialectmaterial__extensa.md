# dialectmaterial/extensa

⭐ 136 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**在 8 GB 笔记本 GPU 上以 112-128 tok/s 运行 35B 模型的推理引擎**

C++20 与 CUDA 从零构建的 LLM 推理引擎，面向 8 GB 以上消费级 NVIDIA GPU，直接读取 Hugging Face safetensors，无需 Python 运行时与权重转换。将 GPU、系统内存、CPU 与 NVMe 协调为单一流水线，提供 OpenAI 兼容服务器、结构化 JSON 输出与空闲休眠（释放全部显存）。限制：仅支持 Linux x86_64，主要目标硬件为 Blackwell（sm_120a）GPU，需 CUDA Toolkit 13.0+ 并从源码编译，模型权重约 46 GB。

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

- 三级内存层级（VRAM + 锁页主机内存 + NVMe io_uring）按需加载 MoE 专家
- OpenAI 兼容服务器：流式 SSE、json_schema 结构化输出、Bearer 认证、/metrics 遥测
- --idle-sleep 释放全部 VRAM（0 MiB），请求到达时透明重载
- DFlash2 投机解码与 Radix 前缀缓存跨会话去重 KV 页

## 适用场景

- 在 8 GB 显存的笔记本 GPU 上本地运行 35B MoE 模型
- 为 OpenAI 兼容客户端（Open WebUI、curl、Python SDK）提供本地推理端点
- 需要 128K 长上下文与结构化 JSON 输出的本地推理
- 笔记本上交替进行 GPU 计算与 LLM 推理，需空闲时释放显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: **Extensa** is a C++20 and CUDA inference engine built from scratch for everyday 8 GB+ consumer GPUs, with no Pytho
> L46: - **Linux x86_64** with an **NVIDIA Blackwell GPU** (`sm_120a`: RTX 5060 / 5070 / 5080 / 5090 / PRO 5000, ≥ 8 GB VR
> L48: - **Build tools:** CUDA Toolkit 13.0+ (12.x+ for `sm_86`/`sm_89`), `g++` (C++20), `ninja`, `liburing`, `libpcre2`, 

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 4 --> 148
    line [16, 136]
```

2026-12-07 16 → 2026-12-09 136（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c80c42e01a02` · [字段定义](../../DATASET.md)*
