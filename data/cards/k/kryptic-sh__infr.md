# kryptic-sh/infr

⭐ 49 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kryptic-sh/infr) · 个人维护

**本地运行模型的推理引擎：为开发者和本地工具提供 OpenAI/Anthropic 兼容服务**

纯 Rust 编写的本地 LLM 推理引擎，Vulkan 优先并带原生 Metal 与 CPU 后端，无 CUDA、未基于 llama.cpp。通过 `infr pull/run/serve/launch` 完成 GGUF 或 safetensors 模型的下载、运行与托管，serve 端点兼容 OpenAI API 与 Anthropic Messages API，支持流式、工具调用、结构化输出、KV 前缀缓存与投机解码；覆盖 85 种模型架构。项目自称 Early WIP，1.0 前不保证向后兼容。提供 brew/AUR/scoop 安装包、预编译归档与 cargo 源码构建（Linux/Windows 需 glslc）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic Messages 双 API 兼容 HTTP 服务端，支持流式与工具调用
- Vulkan/Metal/CPU 三后端，覆盖 85 种 GGUF 架构与 safetensors、EXL3 格式
- 与 llama.cpp/HuggingFace 共享模型缓存，infr compare 可与 llama.cpp 基准 A/B 对比
- infr launch 可启动服务器并对接 claude/codex/aider 等多个客户端 harness

## 适用场景

- 在 AMD/Intel/Apple GPU 本地运行 GGUF 模型并提供 API 服务
- 给 Codex/Claude Code 等 API 客户端接入本地模型后端
- 对同一模型在不同后端上做吞吐基准对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Pure-Rust LLM inference engine — Vulkan-first, with a native Metal backend and a
> L37: infr serve unsloth/Qwen3-1.7B-GGUF:Q4_K_M   # OpenAI-compatible HTTP, 127.0.0.1:8080
> L62: - **Server:** OpenAI-compatible HTTP and Anthropic's Messages API, both with

## 星数曲线

```mermaid
xychart-beta
    title "kryptic-sh/infr 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-12-31 46 → 2027-01-02 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ef8590ae1ea6` · [字段定义](../../DATASET.md)*
