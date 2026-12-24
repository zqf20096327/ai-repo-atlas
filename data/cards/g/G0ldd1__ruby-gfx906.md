# G0ldd1/ruby-gfx906

⭐ 83 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD MI50/MI60 等 gfx906 显卡的本地 LLM 推理引擎**

针对 AMD gfx906 系列 GPU（MI50/MI60/Radeon VII/Radeon Pro VII）的 LLM 推理引擎，使用自研 GPU 内核（native-quant matvec、int8 prefill GEMM、MTP 投机解码）运行 GGUF 模型文件，加载时无损重排权重。以单个 Docker 镜像分发，内置 OpenAI 兼容服务器、Anthropic 端点与终端工具 Ruby-Harness。README 附带在 MI50 32 GB 上对 Qwen 系列多档量化的逐档基准与 KLD 质量核对数据，支持最多两张卡并行与最长 1M 上下文（KV cache 放置主机内存）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行 GGUF 模型，自带 gfx906 GPU 内核与 MTP 投机解码
- 提供 OpenAI 兼容 API 服务器与 Anthropic 端点
- 单 Docker 镜像分发，支持最多 2 张卡（row/tensor 切分）
- README 附带 7 档量化基准与对 llama.cpp 的 KLD 质量核对

## 适用场景

- 在二手 MI50/MI60 上本地跑大模型推理
- 自建 OpenAI 兼容 API 服务供本地应用调用
- 需要图片/视频输入的多模态本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ruby: an LLM inference engine for AMD MI50, MI60, Radeon VII and Radeon Pro VII (gfx906)
> L24: Ruby runs GGUF models on gfx906 with its own GPU kernels: native-quant matvecs, int8 prefill GEMMs, fused Gated
> L26: an OpenAI-compatible API.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f4ba62956b7a` · [字段定义](../../DATASET.md)*
