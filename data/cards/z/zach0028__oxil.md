# zach0028/oxil

⭐ 340 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护

**面向 Apple Silicon 的本地 LLM 推理引擎（Rust + Metal）**

OXIL 是一个面向 Apple Silicon（M1–M6）Mac 的本地 LLM 推理引擎，用纯 Rust 编写并自带 Direct Metal 4 后端，支持 MLX safetensors、自研 FITQ/LDLQ、FP8 safetensors 与零拷贝 GGUF v3 等格式。它以独立二进制 oxil-server 运行，暴露 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic /v1/messages 兼容 API，供本地编码 Agent（Claude Code、OpenCode 等）接入；另提供 oxil bench 评测、Leaderboard 上报与刘海屏遥测 HUD。硬件上针对 36–64 GB 统一内存的 Mac，完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MLX safetensors、FITQ/LDLQ、FP8 E4M3 与零拷贝 GGUF v3 多格式加载
- 暴露 OpenAI 与 Anthropic 兼容 API，可接入 Claude Code / OpenCode 等本地编码 Agent
- 零 Python 依赖的独立 oxil-server 二进制，完全离线运行
- oxil bench --eval --share 评测与社区 Leaderboard 上报

## 适用场景

- 在 64 GB MacBook 上本地运行长上下文编码 Agent
- 在 Mac 上离线加载 Mistral/Qwen/Llama 等量化模型做推理
- 通过 OpenAI 兼容 API 给本地工具链提供模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: OXIL — Low-level LLM engine pushing Apple Silicon to its limits.
> L33: > **Current scope (`v0.3.5` / `0.3.x` multi-format wave)**: OXIL runs **MLX safetensors**, **OXIL FITQ/LDLQ**, **FP
> L37: > - **Stabilized MLX + FITQ + Universal Metal 4**: **`Mistral 5 Nano 95B`** (`26.0 GiB` `OXIL Lite`, `34.94 GiB` `Q

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 372
    line [14, 52, 57, 66, 73, 86, 127, 159, 172, 193, 275, 301, 320, 340, 340]
```

2026-12-14 14 → 2026-12-29 340（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c9a0f563264a` · [字段定义](../../DATASET.md)*
