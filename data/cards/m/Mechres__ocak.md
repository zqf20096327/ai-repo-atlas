# Mechres/ocak

⭐ 150 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Mechres/ocak) · [官网](https://ocak.mechres.dev/) · 个人维护

**给本地 GPU 用户运行 GGUF 模型的 Rust 推理引擎与 API 服务器**

用 Rust 从零编写的 LLM 推理引擎与 API 服务器，通过自研 GLSL/Vulkan 计算内核在消费级显卡上运行 GGUF 模型（可选 HIP 后端，另有 CPU 回退）。支持 50 种模型架构（0.6B 到 95B，含 MoE、混合架构、图像/音频输入与语音输出）、推测解码与长上下文 KV 压缩。提供 OpenAI/Anthropic 兼容 API、内置 Web UI、连续批处理与 Prometheus 指标。预编译二进制支持 Linux/Windows，源码构建需 Rust 与着色器编译器。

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

- 自研 130+ 个 GLSL 计算着色器，经 Vulkan 运行，无需 CUDA/ROCm/llama.cpp
- 支持 50 种模型架构、25 种权重格式，含图像/音频输入与语音输出
- OpenAI 与 Anthropic 兼容 API，含 embeddings、rerank、工具调用与 JSON mode
- 推测解码（MTP、DFlash、prompt lookup）与 4-bit Hadamard KV 压缩

## 适用场景

- 在消费级 AMD/NVIDIA/Intel 显卡上本地运行 GGUF 模型
- 为编码 Agent 或 OpenAI 兼容客户端提供本地模型端点
- 在显存有限的显卡上运行超出 VRAM 的 MoE 模型与长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Ocak** (Turkish: *hearth, forge*) is an LLM inference engine and API server written from
> L7: Open WebUI or Claude Code can use local models directly.

## 星数曲线

```mermaid
xychart-beta
    title "Mechres/ocak 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 163
    line [4, 16, 48, 102, 110, 122, 125, 127, 130, 133, 135, 140, 147, 149, 149]
```

2026-12-14 4 → 2027-01-02 149（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a9c6b6e8323c` · [字段定义](../../DATASET.md)*
