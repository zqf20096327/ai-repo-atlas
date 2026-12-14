# RustingStudio/RustingStrata

⭐ 1,005 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 本地推理引擎，VRAM 放不下的 MoE 专家跑 CPU**

以 Rust 编写的 GGUF 模型推理引擎，面向超出显存容量的 MoE 模型：放不进 VRAM 的专家在 CPU 上与 GPU 计算并行执行，后端支持 CUDA、Vulkan 与实验性 HIP，无需 C++ 构建步骤且不依赖 ggml。提供聊天页面与 OpenAI 兼容服务端，`serve --parallel N` 支持批量并发解码，带 MTP 草稿机制、模型下载、LoRA、图像输入与自更新命令，README 给出与 llama.cpp/vLLM 的吞吐对比表。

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

- MoE 专家超出 VRAM 部分在 CPU 与 GPU 并行执行
- CUDA/Vulkan/HIP 三后端，无 C++ 构建步骤、不依赖 ggml
- OpenAI 兼容服务端与内置聊天页面，`--parallel N` 批量并发解码
- 支持 MTP 草稿、LoRA 适配器与图像输入

## 适用场景

- 在 12 GB 显卡上运行 25 GB 级别的 MoE GGUF 模型
- 给 Open WebUI/SillyTavern 等应用提供本地 OpenAI 兼容接口
- 多用户并发场景下做批量解码推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L109: Run `rustingstrata` with no arguments, or double-click `rustingstrata.exe` on Windows. It starts a server on

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 177 --> 1043
    line [249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971]
```

2026-11-15 249 → 2026-12-14 971（+722）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `64cf6366f6f3` · [字段定义](../../DATASET.md)*
