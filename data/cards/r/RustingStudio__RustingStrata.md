# RustingStudio/RustingStrata

⭐ 1,345 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF LLM 推理引擎：MoE 超出显存的部分跑 CPU**

面向放不进显存的 GGUF 模型（以 MoE 为主）的纯 Rust 推理引擎：放不进显存的专家在 CPU 上与 GPU 工作并行执行。后端支持 CUDA、Vulkan 与实验性 HIP，无 C++ 构建步骤、不依赖 ggml。提供聊天页面与 OpenAI 兼容服务器（Anthropic 格式见描述），支持 `--parallel N` 批量并发解码、Hugging Face 模型下载、LoRA 与图像输入。提供 Windows/Linux 安装脚本、release 二进制与 AUR 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家超出 VRAM 部分自动落到 CPU 并行执行
- CUDA/Vulkan/HIP 三后端，纯 Rust 无 C++ 构建步骤与 ggml 依赖
- OpenAI 兼容服务器与内置聊天页面，支持批量并发解码
- 自带 calibrate、parity 对拍、loadtest 等工具脚本

## 适用场景

- 在 12 GB 显卡上运行 27 GB 级别的 MoE 量化模型
- 为 Open WebUI、Jan、SillyTavern 等提供本地 OpenAI 兼容接口
- 多用户并发场景下的批量推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L121: Run `rustingstrata` with no arguments, or double-click `rustingstrata.exe` on Windows. It starts a server on

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 470 --> 1424
    line [549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086, 1117, 1135, 1156, 1179, 1196, 1213, 1233, 1273, 1292, 1306, 1345]
```

2026-12-01 549 → 2026-12-30 1,345（+796）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4f4fe53d44f6` · [字段定义](../../DATASET.md)*
