# shunte88/eomoe

⭐ 21 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/shunte88/eomoe) · 个人维护

**在单张 8 GB NVIDIA GPU 上运行大型开源 MoE 模型的推理服务器**

单一二进制的 Rust+CUDA 服务器，读取 GGUF 量化的 MoE 与混合架构模型，通过 RAM/NVMe 专家缓存与 VRAM 命中调度，在 8 GB 显存上运行 Qwen、gpt-oss、GLM 等模型。HTTP API 与 llama-server 线兼容，同时提供 OpenAI、Anthropic、Ollama 风格端点，Claude Code、Codex 等客户端可直连。仅支持 NVIDIA GPU（sm_80+），无 AMD/Vulkan/ROCm 后端；提供 cargo 源码构建与 Docker 部署。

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

- 单二进制 Rust+CUDA 服务器，以 llama-server drop-in 形式提供
- 专家缓存机制：专家驻留 RAM/NVMe，使用时缓存到 VRAM 并经 PCIe 流式补送
- 同时提供 OpenAI、Anthropic Messages、Ollama、llama.cpp 原生等多种 HTTP 端点
- 附 eomoe install/serve CLI，可配置 Claude Code、Codex、Grok Build 客户端

## 适用场景

- 在 8 GB 显存的消费级 GPU 上本地运行大参数 MoE 模型
- 为 Claude Code / Codex 提供本地模型后端
- 局域网或 Tailscale 内远程共享一台 GPU 主机的推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary Rust server that runs mixture-of-experts and hybrid models (Q4_K_M / Q4_0 / MXFP4 / NVFP4 / IQ2_XXS 
> L7: NVIDIA GPUs only (CUDA, sm_80 and newer; sm_75 / RTX 20xx is experimental, slower, and not yet tested on a real card
> L55: The API is wire-compatible with llama-server (`e6443bd`). The gates in `tests/phase5_golden.rs` diff it against cap

## 星数曲线

```mermaid
xychart-beta
    title "shunte88/eomoe 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-21"]
    y-axis "stars" 6 --> 22
    line [7, 14, 17, 19, 20, 21, 21]
```

2026-11-29 7 → 2026-12-21 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e9416971c087` · [字段定义](../../DATASET.md)*
