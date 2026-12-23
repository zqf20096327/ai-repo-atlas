# G0ldd1/ruby-gfx906

⭐ 74 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/G0ldd1/ruby-gfx906) · 个人维护

**面向 AMD gfx906 GPU 的 LLM 推理引擎**

针对 AMD MI50、MI60、Radeon VII 与 Radeon Pro VII（gfx906）的 LLM 推理引擎，以 Docker 镜像发行，自带 GPU 内核（原生量化 matvec、int8 prefill GEMM、MTP 投机解码），加载时无损重排权重。运行 GGUF 模型文件，提供 OpenAI 兼容服务器与 Anthropic 端点，支持流式输出、工具调用、结构化输出、嵌入与重排序；上下文最高 262K，Qwen4-35B-A3B 在 KV 缓存放主机内存时可达 1M。README 给出与 llama.cpp 同卡同文件的逐量化测速与 KLD 质量校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 gfx906 卡的自有 GPU 内核与 MTP 无损投机解码
- 提供 OpenAI、Ollama 和 Anthropic 兼容 API 服务器
- 支持一到两块 gfx906 卡（文档含多卡方案）
- 单卡最多 8 个并发槽位，KV 缓存可放主机 RAM

## 适用场景

- 让退役的 AMD MI50/MI60 卡跑本地 GGUF 大模型
- 在本地起 OpenAI 兼容 API 供工具调用与流式对话
- 用 MTP 投机解码提高同卡同文件下的解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Ruby 2.2.0** runs Qwen and Inkling GGUF files and adds experimental Flint and Clef support on AMD gfx906 cards. I
> L207: - **Server:** OpenAI, Ollama and Anthropic APIs, streaming, tool calls, thinking, structured output, embeddings,
> L24: Ruby runs GGUF models on gfx906 with its own GPU kernels: native-quant matvecs, int8 prefill GEMMs, fused Gated

## 星数曲线

```mermaid
xychart-beta
    title "G0ldd1/ruby-gfx906 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 80
    line [8, 9, 16, 21, 23, 26, 32, 40, 44, 51, 52, 56, 63, 70, 74]
```

2026-12-07 8 → 2026-12-23 74（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `13f1dc9d47de` · [字段定义](../../DATASET.md)*
