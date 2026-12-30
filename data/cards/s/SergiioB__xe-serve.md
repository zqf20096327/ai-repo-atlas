# SergiioB/xe-serve

⭐ 187 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护 · 中文 README

**面向 Intel Arc Battlemage GPU 的本地 LLM 推理引擎**

基于 Intel Level-Zero 的 C++20 独立 LLM 推理引擎，针对 Linux 上的 Intel Arc Battlemage 离散 GPU（B570/B580/Pro B50/B60/B65/B65 Super/B70）提供预编译内核。原生运行 EXL3、XeBit、MXFP4、FP8、INT4 QAT、BF16 共 6 种量化格式的 Hugging Face 公开权重，支持 11 个模型家族。提供 OpenAI Chat、Anthropic Messages、OpenAI Responses 兼容 API，含无损投机解码、VRAM→RAM→NVMe 三级 MoE 专家流、1M 上下文与多卡张量/流水线并行。不经 oneAPI/SYCL/Python/PyTorch，依赖 g++ 与 libze1，可经源码、tarball 或 Docker 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++20 + Level-Zero，无 oneAPI/SYCL/Python/PyTorch 依赖
- 原生零转换运行 EXL3 等 6 种量化格式的 Hugging Face 权重
- OpenAI Chat、Anthropic Messages、OpenAI Responses 兼容 API
- 三级 VRAM→RAM→NVMe MoE 流式加载与 --tp 2/--pp auto/--ep 2 多卡扩展

## 适用场景

- 在 Intel Arc B580/B65 等显卡上本地运行大语言模型
- 为本地推理服务接入 Claude/Codex/OpenCode 等编码 Agent
- 在 16 GB 内存 PC 上通过 NVMe 流式加载超出显存容量的 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: xe-serve: Standalone C++20 Level-Zero Inference Engine for Intel Arc
> L14: `xe-serve` is a standalone C++20 LLM inference engine built directly on Intel Level-Zero with prebuilt, 0-spill Xe2
> L19: - **Quality-first serving:** exposes OpenAI Chat, Anthropic Messages (`/v1/messages`), and OpenAI Responses (`/v1/r

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 22 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 203
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142, 150, 155, 157, 158, 160, 168, 173, 187]
```

2026-12-06 18 → 2026-12-30 187（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `54b9e69c97de` · [字段定义](../../DATASET.md)*
