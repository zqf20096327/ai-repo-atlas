# amarbarosys/mojo-baro

⭐ 15 · Mojo · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/amarbarosys/mojo-baro) · 个人维护

**纯 Mojo 编写的本地 LLM 推理引擎，面向 AMD RDNA3 显卡**

用 Mojo 从内核到前端的端到端 LLM 推理引擎：GEMM/GEMV、注意力、MoE 路由等 GPU 内核全部手写，运行时不含 Python 与厂商内核库。首发针对 RX 7900 XTX（gfx1100/RDNA3，24GB）调优，CUDA（sm_86）构建可编译但尚未作为支持路径，Vulkan 尚无后端。读取 GGUF 模型文件，在同一端口提供 OpenAI、Anthropic、Ollama 兼容的 HTTP API 及浏览器页面；默认启用 MTP 投机解码；MoE 专家可分层到主存运行。需 Linux、ROCm 7.2+，通过 git clone 与 uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核、解码循环、投机验证与前端全部为 Mojo 代码，运行时无 Python 与厂商内核库
- 同一端口提供 OpenAI /v1/*、Anthropic /v1/messages、Ollama /api/* 三种兼容 API 及浏览器页面
- 默认 MTP 投机解码（k=2/k=3），输出与 plain greedy 解码逐 token 一致
- 覆盖 Q4_0 至 BF16/F32 量化，MoE 专家可分层至主机 RAM

## 适用场景

- 在 7900 XTX 等 AMD 消费级显卡上本地跑 GGUF 模型推理
- 用现有 OpenAI/Anthropic/Ollama 客户端接入本地模型服务
- 通过投机解码与量化分层在 24GB 显存内运行大体积 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An LLM inference engine written in Mojo, end to end:
> L10: One GGUF file in, chat out over OpenAI-, Anthropic- and Ollama-compatible HTTP
> L44: - **One server, three APIs.** OpenAI (`/v1/*`), Anthropic (`/v1/messages`, so

## 星数曲线

```mermaid
xychart-beta
    title "amarbarosys/mojo-baro 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 15]
```

2026-12-14 11 → 2026-12-19 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9203d3f620a0` · [字段定义](../../DATASET.md)*
