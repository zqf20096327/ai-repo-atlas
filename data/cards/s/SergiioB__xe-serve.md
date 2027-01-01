# SergiioB/xe-serve

⭐ 231 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的本地 LLM 推理引擎**

基于 Intel Level-Zero 的 C++20 LLM 推理引擎，面向 Linux 上的 Intel Arc Battlemage 独显（B570 至 Pro B70，10–32 GB VRAM）。内置 Xe2 AOT 内核包，原生执行 KroQ 量化并零转换加载公开 EXL3/XeBit 等格式；支持 VRAM→RAM→NVMe 三层 MoE 专家流式读取、1M 单卡上下文与多卡并行。对外暴露 OpenAI Chat/Responses 与 Anthropic Messages 兼容 API，支持无损投机解码。不依赖 oneAPI/SYCL/Python/PyTorch，提供源码编译、预编译 tarball 与 Docker 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 KroQ 量化与零转换 EXL3/XeBit 权重加载
- OpenAI Chat/Responses 与 Anthropic Messages 兼容 API
- VRAM→RAM→NVMe 三层 MoE 流式读取，覆盖 16 GB RAM PC
- 12 个模型引擎，支持多卡 --tp/--pp/--ep 扩展

## 适用场景

- 在 Intel Arc B580/B65 等 GPU 上本地运行量化 LLM
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容推理后端
- 在 16 GB RAM 的低配 PC 上通过 NVMe 流式运行大 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: `xe-serve` is a standalone C++20 LLM inference engine built directly on Intel Level-Zero with prebuilt, 0-spill Xe2
> L19: - **Quality-first serving:** exposes OpenAI Chat, Anthropic Messages (`/v1/messages`), and OpenAI Responses (`/v1/r
> L42: Docker images are published at `ghcr.io/sergiiob/xe-serve:stable` (`:edge` for pre-releases). See `docs/UPGRADING.m

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 24 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 252
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142, 150, 155, 157, 158, 160, 168, 173, 187, 194, 231]
```

2026-12-06 18 → 2027-01-01 231（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `eaf59ffb873f` · [字段定义](../../DATASET.md)*
