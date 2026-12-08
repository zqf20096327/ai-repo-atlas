# RustingStudio/RustingStrata

⭐ 859 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 模型推理引擎，让超出显存的 MoE 模型在本地运行**

面向本地部署场景的纯 Rust LLM 推理引擎，读取 GGUF 格式模型，针对放不进显存的 MoE 模型设计：装不下的专家在 CPU 上与 GPU 计算并行执行。提供 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 构建步骤、不依赖 ggml。附带聊天页面与 OpenAI 兼容服务器（另列 Anthropic），支持批量并行解码、Hugging Face 下载模型与 LoRA。基准表给出与 llama.cpp、vLLM 的对比数据。Windows/Linux 提供安装脚本与二进制，AUR 有打包。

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

- MoE 专家超出显存部分落在 CPU 与 GPU 并行执行
- CUDA/Vulkan/HIP 三种 GPU 后端，无 C++ 构建步骤
- OpenAI 兼容服务器与内置聊天页面，--parallel 批量并行解码
- 支持 Qwen3/DeepSeek/GLM/Flint 等 GGUF 模型与 MTP draft

## 适用场景

- 在 12 GB 显存的显卡上运行 25 GB 以上的 MoE 模型
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地推理后端
- 多人同时使用时的批量并发解码服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 79 --> 876
    line [145, 195, 214, 226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 810]
```

2026-11-08 145 → 2026-12-08 810（+665）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `555c0dff698d` · [字段定义](../../DATASET.md)*
