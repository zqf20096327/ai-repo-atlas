# guoqingbao/xinfer

⭐ 365 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 的本地 LLM 推理运行时：无需 Python/PyTorch**

以 Rust 实现的 LLM 推理引擎，运行时零 Python/PyTorch 依赖，通过 CLI 启动模型并默认在 8000 端口提供 OpenAI 兼容 API、在 8001 端口提供内置聊天 Web UI。机制上提供 Flash Attention/FlashInfer/CUDA Graphs、continuous batching、prefix caching、KV cache 量化压缩（turbo3/turbo4/turbo8/fp8）、ISQ 在线量化、推测解码（MTP/DFlash2）、MoE expert offloading、多机张量并行与 PD 分离。支持 Safetensors/GGUF 格式与多模态、MCP 工具调用、结构化输出。源码构建需 Rust 编译器，CUDA Toolkit 可选（Metal 路径用 Xcode 工具链）。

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

- 纯 Rust 后端，无 PyTorch 与 Python 运行时依赖，另有可选 PyO3 Python 绑定
- TurboQuant KV cache 压缩（2–4 bit）与 ISQ 在线量化，支持 GGUF/Safetensors
- OpenAI/Anthropic 兼容 API、内置聊天 Web UI、MCP 工具调用与结构化输出
- 支持多机张量并行（TCP NCCL bootstrap）与 Prefill-Decode 分离部署

## 适用场景

- 在消费级 GPU 上本地部署 30B+ MoE 模型并通过 API 服务
- 为 agent 工具（xbot/Claude Code/Goose 等）提供本地推理后端
- 在 macOS Metal 或 Linux/Windows CUDA 环境用同一二进制运行推理
- 长上下文场景下用 KV 压缩扩展可容纳的 token 数

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, built-in ChatGPT-style Web UI, MCP tool calling, structur
> L192: > **Tip:** By default, xInfer starts an OpenAI-compatible API server at `http://localhost:8000`. Add `--ui-server`

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 353 --> 366
    line [354, 356, 357, 359, 360, 362, 363, 364, 365]
```

2026-11-19 354 → 2026-12-18 365（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `d6dacb3da580` · [字段定义](../../DATASET.md)*
