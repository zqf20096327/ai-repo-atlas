# ZackO2o/Hy4.1-Flash-4x2080Ti

⭐ 56 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ZackO2o/Hy4.1-Flash-4x2080Ti) · 个人维护 · 中文 README

**在 4×2080Ti 上运行 Hunyuan 63.5B MoE 的 C++/CUDA 推理引擎**

纯 C++20/CUDA SM75 实现的推理引擎，无 Python/PyTorch 运行时依赖，编译为单一原生二进制，提供 OpenAI 与 Anthropic 格式的 HTTP API。面向在改造版 RTX 2080 Ti（22GB）多卡环境运行 Tencent-Hunyuan Hy4.1-flash-INT4 的用户，模型权重放在 Hugging Face/ModelScope 下载。核心机制包括 4 卡张量并行、三层 KV 分级（VRAM/NUMA UVA/主机前缀缓存）、投机解码树与 CUDA Graph 回放；README 标注吞吐与长上下文检索基准，并要求 Linux、CUDA ≥12.4、CMake ≥3.24 的构建环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Python/PyTorch 的原生 C++20/CUDA 单二进制推理引擎
- 三层 1M-token KV 层级：VRAM + NUMA UVA + DDR4 前缀缓存
- 支持 OpenAI /v1/chat/completions 与 Anthropic /v1/messages API
- DFly2.1 投机解码树与 CUDA Graph 启动期捕获

## 适用场景

- 在消费级 Turing 多卡服务器上运行 63.5B MoE 模型推理
- 需要百万 token 上下文的长文档检索问答
- 通过 OpenAI 兼容 API 接入自有应用并支持图像输入与工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: *100% Clean-Room Native C++20 & CUDA SM75 Inference Engine for `Tencent-Hunyuan/Hy4.1-flash-INT4`. Zero Python. Zer
> L92:  Accepts OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic (`/v1/messages`) SSE/JSON requests. Attache
> L117: - **Hardware**: 4× NVIDIA RTX 2080 Ti 22GB (or SM75+ GPUs with ≥ 88 GiB aggregate VRAM), ≥ 160 GiB RAM (256 GiB re

## 星数曲线

```mermaid
xychart-beta
    title "ZackO2o/Hy4.1-Flash-4x2080Ti 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 27 --> 58
    line [29, 55, 56]
```

2026-12-28 29 → 2027-01-01 56（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `67b40952341b` · [字段定义](../../DATASET.md)*
