# lunaroute/lunatic-local

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lunaroute/lunatic-local) · 组织维护

**纯 Rust 单二进制本地推理服务器：跑 LLM、视觉与语音转写**

由 LunaRoute 开发的本地 AI 推理引擎，以单个 Rust 二进制提供 HTTP 服务：支持 GGUF 量化的 LLM 与视觉模型、决策类端点（/v1/decisions、/v1/systemone）以及语音转写（/v1/audio/transcriptions），提供 OpenAI/Anthropic 兼容 API。内置手写 Metal/CUDA/Vulkan 内核，无 Python 与 cuBLAS/NCCL 依赖；附 probe 命令探测本机 GPU 与内存并给出可运行模型清单。预编译包覆盖 macOS Apple Silicon 与 Linux CUDA/Vulkan，亦可 cargo 从源码构建（Rust 1.85+）。另提供可嵌入的 lunatic-asr Rust crate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行，无 Python、cuBLAS、NCCL 及外部依赖（macOS）
- 原生 Metal 4 / CUDA / Vulkan 1.3 内核，覆盖 23 种 GGUF 量化
- 同一加载模型同时提供 Chat 与决策端点，共享 GPU 前缀缓存
- 提供 AGENTS.md 指南供 Claude Code、Codex、Cursor 等 agent 自动化部署

## 适用场景

- 在本机 GPU 上启动 OpenAI/Anthropic 兼容的推理 API 服务
- 运行 Whisper/Cohere Transcribe 等模型做本地语音转写
- 用 probe 命令查看本机硬件能运行哪些模型与量化版本
- 在 Rust 应用中嵌入 GPU 语音转写能力

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Zero-bloat, bandwidth-saturated local AI inference in Rust.
> L16: - **Single binary, zero bloat:** Pure Rust — no Python, `cuBLAS`, `NCCL`, or external deps on macOS.
> L89: Point any SDK, IDE, or CLI tool at `OPENAI_BASE_URL=http://127.0.0.1:8080/v1` or `ANTHROPIC_BASE_URL=http://127.0.0

## 星数曲线

```mermaid
xychart-beta
    title "lunaroute/lunatic-local 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 19
    line [14, 15, 17, 18]
```

2026-12-20 14 → 2026-12-25 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9108954c4581` · [字段定义](../../DATASET.md)*
