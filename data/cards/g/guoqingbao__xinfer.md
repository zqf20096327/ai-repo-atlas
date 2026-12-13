# guoqingbao/xinfer

⭐ 363 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 实现的 LLM 推理引擎：免去 PyTorch/Python 依赖**

用 Rust 从头实现的 LLM 推理运行时：加载 HuggingFace 模型 ID 或本地权重（Safetensors/GGUF，支持 FP8、AWQ、NVFP4、ISQ 在线量化等格式），启动 OpenAI/Anthropic 兼容 API 与内置聊天 Web UI。核心机制包括 TurboQuant 2–4 bit KV cache 压缩、连续批处理、前缀缓存、MTP/外部草稿模型投机解码、MoE expert 卸载到主机内存、多节点张量并行与 PD 分离部署，以及 MCP 工具调用与结构化输出。提供 DEB/npm/Python wheel 安装包，也可用 Cargo 或 Docker 从源码构建；GPU 路径依赖 CUDA 或 Metal 工具链。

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

- OpenAI/Anthropic 兼容 API 与内置 ChatGPT 风格 Web UI
- TurboQuant 2–4 bit KV cache 压缩（最高 4.7×），支持消费级 GPU 运行 30B+ 模型
- 支持 MTP/DFlash2 投机解码、MoE expert 卸载与多节点张量并行（TCP NCCL）
- MCP 工具调用、llguidance 结构化输出、embedding 与 tokenizer 端点

## 适用场景

- 在没有 Python 环境的服务器上部署本地 LLM 推理服务
- 用 KV cache 压缩在 24/32 GB 消费级 GPU 上运行长上下文大模型
- 为支持 OpenAI 兼容接口或 MCP 的 agent 提供本地推理后端
- 跨多机多卡做大规模 MoE 模型的张量并行与 PD 分离部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, built-in ChatGPT-style Web UI, MCP tool calling, structur
> L40: xinfer --m Qwen/Qwen3.6-27B-FP8 --kvcache-dtype turbo4 --ui-server

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 353 --> 364
    line [354, 356, 357, 359, 360, 362, 363, 363]
```

2026-11-14 354 → 2026-12-13 363（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `8785c79a9fe7` · [字段定义](../../DATASET.md)*
