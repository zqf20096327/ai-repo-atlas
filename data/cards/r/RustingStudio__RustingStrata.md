# RustingStudio/RustingStrata

⭐ 905 · Rust · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 本地推理引擎，MoE 模型超出显存也能跑**

用 Rust 编写的 GGUF 模型推理引擎，针对放不进显存的 MoE 模型：放不下的 expert 在 CPU 上与 GPU 工作并行执行，支持 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 构建步骤、不依赖 ggml。提供聊天页面与 OpenAI 兼容服务器，serve --parallel 可批量解码多客户端请求，支持 MTP draft 与 LoRA、图像输入，模型可从 Hugging Face 缓存读取。Windows/Linux 提供脚本安装与二进制，另有 AUR 包。README 给出与 llama.cpp、vLLM 的吞吐对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE expert 超出显存部分在 CPU 上与 GPU 并行执行
- 支持 CUDA/Vulkan/HIP 三种后端，无 C++ 构建步骤、无 ggml
- OpenAI 兼容服务器与内置聊天页面，serve --parallel 批量解码
- 从 Hugging Face 或 llama.cpp 缓存发现与下载模型

## 适用场景

- 在 12 GB 显卡上运行 27 GB 级别的 MoE GGUF 模型
- 给 Open WebUI、Jan、SillyTavern 等应用提供本地推理后端
- 多用户并发场景下部署本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L113: Any app that takes an OpenAI-compatible address can use `http://127.0.0.1:8080/v1` (Open WebUI, Jan, SillyTavern,

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 159 --> 972
    line [226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 905]
```

2026-11-12 226 → 2026-12-11 905（+679）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c990932910a3` · [字段定义](../../DATASET.md)*
