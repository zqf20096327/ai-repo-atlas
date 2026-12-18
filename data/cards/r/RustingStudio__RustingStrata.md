# RustingStudio/RustingStrata

⭐ 1,086 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**纯 Rust 的 GGUF 本地 LLM 推理引擎，超出显存的 MoE 模型 CPU/GPU 混合运行**

以 Rust 编写的 GGUF 模型推理引擎：放不进显存的 MoE 专家在 CPU 上与 GPU 计算同时执行，支持 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 构建步骤。提供聊天页面与 OpenAI 兼容服务器（含 `--parallel` 批量并发解码），模型可从 Hugging Face 下载。README 给出与 llama.cpp、vLLM 在 RTX 3060 12 GB 上的吞吐对比数据。Windows/Linux 提供一键安装脚本、二进制发布与 AUR 包，支持 `update` 自更新。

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

- MoE 专家显存外部分：CPU/GPU 同时执行，无需全部装入 VRAM
- CUDA/Vulkan/HIP 三后端，纯 Rust 无 C++ 构建步骤
- OpenAI 兼容服务器与内置聊天页面，`--parallel` 批量并发解码
- 支持 LoRA 适配器、图像输入、RPC 多机分层与校准工具

## 适用场景

- 在 12 GB 显存显卡上运行数十 GB 的 MoE GGUF 模型
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地 OpenAI 兼容接口
- 多人同时使用时的批量并发推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L109: Run `rustingstrata` with no arguments, or double-click `rustingstrata.exe` on Windows. It starts a server on

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 205 --> 1166
    line [285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756, 810, 859, 905, 927, 946, 971, 1005, 1040, 1056, 1086]
```

2026-11-19 285 → 2026-12-18 1,086（+801）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60e9669b139e` · [字段定义](../../DATASET.md)*
