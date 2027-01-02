# RustingStudio/RustingStrata

⭐ 1,381 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**本地运行 GGUF MoE 模型的纯 Rust 推理引擎**

面向超出显存容量的 MoE 模型的 GGUF 推理引擎：装不进 VRAM 的专家在 CPU 上与 GPU 工作同时运行，支持 CUDA/Vulkan/HIP 后端，无 C++ 构建步骤。提供浏览器聊天页、终端对话与 OpenAI/Anthropic 兼容服务器，可从 Hugging Face 下载模型，支持 KV codec 缓存压缩、LoRA 适配器与 MCP 工具调用。Windows/Linux 提供脚本安装与二进制发布，另有 AUR 包。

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

- 超出 VRAM 的专家在 CPU 上与 GPU 并行运行
- OpenAI 与 Anthropic 兼容 API 服务器与聊天页
- 支持 KV codec（历史 KV 缓存缩小 10 倍）与 MTP
- CUDA/Vulkan/HIP 三后端，纯 Rust 无 C++ 构建步骤

## 适用场景

- 在 12 GB 显卡上运行超出显存的 35B 级 MoE 模型
- 给 Open WebUI、SillyTavern 等应用提供本地 OpenAI 兼容接口
- 在 NVIDIA/AMD/Intel GPU 或 Apple Silicon 上跑本地推理

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L9: step and no ggml for language inference. It has a chat page and an OpenAI-compatible server.
> L101: - Chat in the terminal or in the browser, or point another app at it over the OpenAI or Anthropic API.

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 595 --> 1438
    line [665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273, 1292, 1306, 1345, 1361, 1368, 1368]
```

2026-12-04 665 → 2027-01-02 1,368（+703）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8e18b9ec8305` · [字段定义](../../DATASET.md)*
