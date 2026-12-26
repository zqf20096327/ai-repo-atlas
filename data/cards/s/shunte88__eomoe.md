# shunte88/eomoe

⭐ 22 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shunte88/eomoe) · 个人维护

**在 8 GB NVIDIA GPU 上运行大型开源 MoE 模型的推理服务器**

单二进制 Rust + CUDA 本地推理服务器，兼容 llama-server 的 HTTP API，面向想在消费级 8 GB GPU 上运行 MoE 与混合架构大模型的用户。核心机制：专家权重驻留 RAM、常用专家缓存 VRAM、未命中经 PCIe 流式读取，KV 缓存默认 q8_0 量化；支持 OpenAI chat/completions、OpenAI Responses、Anthropic Messages、Ollama 与 llama.cpp 原生端点。限制：仅支持 NVIDIA CUDA（sm_80+，sm_75 实验性），无 AMD/Vulkan/ROCm 后端；LoRA 支持限定部分权重类型。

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

- 兼容 llama-server HTTP API，Claude Code/Codex/OpenAI/Ollama 客户端可直接使用
- 专家驻留 RAM + VRAM 缓存 + PCIe 流式读取，8 GB 显卡运行 30B+ 级模型
- 多协议端点：OpenAI、Anthropic Messages、Ollama、llama.cpp 原生补全
- LoRA 加载合并、结构化输出（json_schema）、prompt 前缀 KV 缓存复用

## 适用场景

- 在 8 GB 显卡本地运行大型 MoE 编码模型配合 Claude Code/Codex
- 为只支持 Ollama API 的工具提供本地后端
- 通过 SSH 隧道/Tailscale/LAN 在笔记本上远程访问 GPU 服务器推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # eomoe - everyman's own MoE: big open models on one 8 GB GPU
> L5: A single-binary Rust server that runs mixture-of-experts and hybrid models (Q4_K_M / Q4_0 / MXFP4 / NVFP4 / IQ2_XXS 
> L58: The API is wire-compatible with llama-server (`e6443bd`). The gates in `tests/phase5_golden.rs` diff it against cap

## 星数曲线

```mermaid
xychart-beta
    title "shunte88/eomoe 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-26"]
    y-axis "stars" 6 --> 23
    line [7, 14, 17, 19, 20, 21, 22]
```

2026-11-29 7 → 2026-12-26 22（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `57460960b8f8` · [字段定义](../../DATASET.md)*
