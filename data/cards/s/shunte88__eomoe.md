# shunte88/eomoe

⭐ 25 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shunte88/eomoe) · 个人维护

**在单张 8 GB NVIDIA GPU 上运行大型开源 MoE 模型的本地推理服务器**

单二进制 Rust 推理服务器，读取 Q4_K_M/MXFP4/IQ2 等 GGUF 量化格式的 MoE 与混合架构模型，将专家权重置于 RAM/NVMe、活跃专家缓存在 VRAM，通过 PCIe 流式补齐，目标是在 8 GB 显存上运行 Qwen3-Coder、gpt-oss、GLM 等模型。提供与 llama-server 兼容的 HTTP API（OpenAI、Anthropic、Ollama 端点），供 Claude Code、Codex 等客户端不改配置接入。限制：仅支持 NVIDIA GPU（CUDA，sm_80 及以上），无 AMD/Vulkan/ROCm 后端；默认源码编译。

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

- 专家权重存 RAM、活跃专家缓存 VRAM 的分层加载机制，支持 RAM 以外部分从 NVMe 读取
- 与 llama-server 线级兼容的 HTTP API，覆盖 OpenAI/Anthropic/Ollama/llama.cpp 原生端点
- q8_0 KV 缓存默认与 prompt 前缀 KV 复用，n-gram 提示查找解码加速
- 提供 docker compose 与 GHCR 发行镜像部署、systemd 单元与远程访问（SSH 隧道/Tailscale/LAN）配置

## 适用场景

- 在 8 GB 显存的消费级 GPU 上本地运行大参数 MoE 代码模型
- 为 Claude Code、Codex 等编程 agent 提供本地模型后端
- 为只支持 Ollama API 的工具提供本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary Rust server that runs mixture-of-experts and hybrid models (Q4_K_M / Q4_0 / MXFP4 / NVFP4 / IQ2_XXS 
> L68: The API is wire-compatible with llama-server (`e6443bd`). The gates in `tests/phase5_golden.rs` diff it against cap

## 星数曲线

```mermaid
xychart-beta
    title "shunte88/eomoe 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-12-04 19 → 2027-01-02 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `82028ad2b8a9` · [字段定义](../../DATASET.md)*
