# faisalmumtaz89/Lumen

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/faisalmumtaz89/Lumen) · 个人维护

**Rust 编写的 LLM 推理引擎，面向 Apple Silicon 与 NVIDIA GPU**

单个自包含二进制的 LLM 推理与推理服务工具：一条命令完成模型下载、格式转换与 GPU 常驻运行，内置 CUDA/Metal 内核、BPE 分词器与 .lbc 模型格式，无 PyTorch/ONNX/Python 依赖。提供 OpenAI 与 Anthropic 兼容的 HTTP 服务（SSE 流式、工具调用），并支持 Qwen-Image 文生图（仅 CUDA）。目前验证 Qwen3.5/3.8 系列，公开 API 与格式尚不稳定，部署前需阅读 Production deployment 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制、零 ML 依赖，原生 CUDA/Metal 内核与 NVRTC 运行时 JIT 编译
- OpenAI/Anthropic 兼容 HTTP 服务，SSE 流式与模板驱动工具调用
- 一条命令完成下载→转换→运行，权重 GPU 常驻优化 batch-1 解码延迟
- 支持 HF checkpoint 导入（NVFP4/FP8/INT4，仅 CUDA）与文生图服务器

## 适用场景

- 在 Mac 或 NVIDIA GPU 上本地运行 Qwen 系列模型生成文本
- 搭建兼容 OpenAI/Anthropic API 的本地推理服务
- 按 CUDA 或 Metal 后端选择预编译二进制快速部署

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: **LLM inference in Rust, for Apple Silicon and NVIDIA CUDA.**
> L62: - **OpenAI- and Anthropic-compatible HTTP server** with SSE streaming and template-driven tool calls; optional per-

## 星数曲线

```mermaid
xychart-beta
    title "faisalmumtaz89/Lumen 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-30 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `703a555a7700` · [字段定义](../../DATASET.md)*
