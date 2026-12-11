# thewh1teagle/lapid

⭐ 3 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/thewh1teagle/lapid) · 个人维护

**纯 Rust 跨 GPU 的 LLM/语音/视觉推理引擎**

以纯 Rust 实现的统一推理引擎，覆盖 LLM、语音转文本、文本转语音与视觉四类任务；模型可从 Hugging Face Hub 或本地 .gguf 文件直接加载，GPU 后端涵盖 CUDA/Vulkan/Metal/WebGPU 并带 CPU 回退，驱动在运行时拾取。提供 CLI（lapid run/serve，含 OpenAI API 与聊天 UI）与 Rust 库两种用法，命令与 GGUF 文件兼容 llama.cpp，支持运行时 steering 文件调节聊天模型行为，并导出 C API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单引擎覆盖 LLM、语音转文本、文本转语音、视觉
- 支持 CUDA、Vulkan、Metal、WebGPU 四种 GPU 后端与 CPU 回退
- lapid serve 提供兼容 OpenAI API 的服务与聊天 UI
- 运行时 steering 文件可调节聊天模型行为

## 适用场景

- 在多种 GPU（含非 NVIDIA）上本地运行 GGUF 模型
- 通过 OpenAI 兼容 API 在本地部署模型服务
- 用 Rust 库集成语音转文本与张量计算

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L2:  Lapid: one Rust engine for LLMs, speech to text, text to speech and vision
> L15: - 📦 **Just `cargo add`**: builds anywhere with plain Rust; GPU drivers are picked up at runtime.
> L17: - 🖥️ **Every GPU**: CUDA, Vulkan, Metal and WebGPU, with a fast CPU fallback.

## 星数曲线

```mermaid
xychart-beta
    title "thewh1teagle/lapid 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `752247d29fcb` · [字段定义](../../DATASET.md)*
