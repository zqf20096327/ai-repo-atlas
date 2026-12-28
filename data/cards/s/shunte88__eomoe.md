# shunte88/eomoe

⭐ 23 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shunte88/eomoe) · 个人维护

**单二进制本地推理服务器：8 GB NVIDIA GPU 上跑大 MoE 模型**

用 Rust + CUDA 编写的单二进制推理服务器，将 MoE 与混合架构模型的专家权重置于 RAM/NVMe、仅缓存活跃专家到 VRAM，从而在 8 GB 显存上运行 30B–125B 级 GGUF 量化模型。与 llama-server 线协议兼容，暴露 OpenAI Chat/Responses、Anthropic Messages、Ollama 及 llama.cpp 原生端点；内置 prompt-lookup 草稿解码与 q8_0 KV 缓存；仅支持 NVIDIA sm_80+ GPU，无 AMD/Vulkan/ROCm 后端。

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

- 专家缓存于 RAM、活跃专家流式载入 VRAM 的 MoE 推理机制
- 兼容 llama-server 线协议：OpenAI / Anthropic / Ollama 端点（LL62-67）
- 默认 q8_0 KV 缓存与 prompt-lookup 草稿解码
- 提供 docker compose、ghcr.io 发布镜像与 systemd 单元部署

## 适用场景

- 在 8 GB 显卡上本地运行 Qwen3-Coder 等 MoE 模型写代码
- 为 Claude Code / Codex 提供本地模型后端
- 通过 Ollama 兼容 API 供只讲 Ollama 协议的工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # eomoe - everyman's own MoE: big open models on one 8 GB GPU
> L5: A single-binary Rust server that runs mixture-of-experts and hybrid models (Q4_K_M / Q4_0 / MXFP4 / NVFP4 / IQ2_XXS 
> L58: The API is wire-compatible with llama-server (`e6443bd`). The gates in `tests/phase5_golden.rs` diff it against cap

## 星数曲线

```mermaid
xychart-beta
    title "shunte88/eomoe 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6 --> 24
    line [7, 14, 17, 19, 20, 21, 22, 23, 23]
```

2026-11-29 7 → 2026-12-28 23（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2bdfefa4b736` · [字段定义](../../DATASET.md)*
