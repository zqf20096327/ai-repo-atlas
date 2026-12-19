# Mechres/ocak

⭐ 48 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mechres/ocak) · 个人维护

**本地 LLM 推理引擎与 OpenAI/Anthropic 兼容 API 服务器（Rust）**

以 Rust 从零编写的 LLM 推理引擎与 API 服务器，通过自研 Vulkan 计算内核在 GPU 上运行 GGUF 模型，另有可选 HIP 后端与 x86-64 CPU 回退。提供 OpenAI 与 Anthropic 兼容的 API 端点，覆盖 chat、completions、embeddings、audio 等，带 Web UI、Prometheus 指标与终端监控。支持投机解码、分页 8-bit KV 缓存与 MoE 专家溢出到主存，使 12 GB 显存的消费级 AMD GPU 可承载 1.7B–35B 参数模型。预编译二进制仅需 Vulkan 1.3 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 100+ GLSL 计算着色器驱动的 Vulkan GPU 后端，可选 HIP 与 CPU 回退
- 提供 OpenAI/Anthropic 兼容 API、连续批处理（最多 8 请求）与 Web UI
- 投机解码（MTP）、分页 8-bit KV 缓存与 MoE 专家主存溢出
- 支持 Qwen/Llama/Gemma/LFM/Xing/Inkling 等多种架构与 23 种权重量化格式

## 适用场景

- 在消费级 AMD GPU 上本地运行 GGUF 格式的开源大模型
- 为 OpenAI SDK、Open WebUI 或 Claude Code 等客户端提供本地 API 后端
- 在 12 GB 显存上跑超出显存容量的 MoE 模型与长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L6: CPU fallback. It serves OpenAI- and Anthropic-compatible APIs, so tools like the OpenAI SDKs,
> L27: - **API server.** OpenAI chat / completions / embeddings / audio, Anthropic Messages, streaming, document attachmen

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 52
    line [4, 16, 48]
```

2026-12-14 4 → 2026-12-19 48（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `5e3b5595cbb9` · [字段定义](../../DATASET.md)*
