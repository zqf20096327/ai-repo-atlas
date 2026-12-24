# G0ldd1/ruby-gfx906

⭐ 81 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD gfx906 GPU 的本地 LLM 推理引擎**

针对 MI50、MI60、Radeon VII 等 gfx906 卡的 GGUF 推理引擎，自带 GPU 内核（原生量化矩阵乘、int8 prefill GEMM、MTP 投机解码），加载时无损重排权重，提供 OpenAI 兼容 API 与 Anthropic 端点，以单一 Docker 镜像分发，另含终端用 Ruby-Harness。支持图像/视频输入（可选 GPU 视觉编码器）、最多 8 并发槽位、双卡行/张量切分，上下文可至 1M tokens（KV cache 放主存）。README 以在 MI50 32GB 上与 llama.cpp 的同卡同文件测速为主要内容，MIT 许可，注明在 MI50 32GB 与 ROCm 7.14 下测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有 GPU 内核与 MTP 投机解码，加载时无损重排权重
- OpenAI 兼容服务器与 Anthropic 端点，单一 Docker 镜像
- 支持图像/视频输入与可选 GPU 视觉编码器
- 单卡最多 8 并发槽位，双卡行/张量切分，上下文至 1M tokens

## 适用场景

- 在 MI50/MI60 等 gfx906 显卡上本地运行 GGUF 大模型
- 为本地模型提供 OpenAI 兼容 API 服务
- 单卡低显存下多用户并发推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ruby: an LLM inference engine for AMD MI50, MI60, Radeon VII and Radeon Pro VII (gfx906)
> L17: **Ruby 2.2.1** runs Qwen and Inkling GGUF files and includes experimental Flint and Clef support on AMD gfx906 card
> L24: Ruby runs GGUF models on gfx906 with its own GPU kernels: native-quant matvecs, int8 prefill GEMMs, fused Gated

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 88
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70, 74, 81]
```

2026-12-07 8 → 2026-12-24 81（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e19ca5df4ffd` · [字段定义](../../DATASET.md)*
