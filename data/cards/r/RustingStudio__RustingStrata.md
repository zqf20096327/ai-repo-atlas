# RustingStudio/RustingStrata

⭐ 756 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**本地运行 GGUF MoE 模型的纯 Rust 推理引擎，供开发者使用**

用 Rust 编写的 GGUF 模型推理引擎：将放不进显存的 MoE 专家张量放在 CPU 上与 GPU 计算并行执行，支持 CUDA、Vulkan 与实验性 HIP 后端，无 C++ 构建步骤。提供聊天页面与 OpenAI 兼容服务器，支持 --parallel 多请求批量解码，可从 Hugging Face 或 llama.cpp 缓存读取模型。README 给出与 llama.cpp 的对比基准数据；许可证为 RustingStrata License 1.0（L157 起，未完整展示）。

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

- MoE 专家显存外溢部分在 CPU 与 GPU 并行运行
- OpenAI 兼容服务器与内置聊天页面
- 支持 CUDA/Vulkan/HIP 后端，无 C++ 构建步骤与 ggml
- --parallel 批量解码支持多客户端并发

## 适用场景

- 在显存不足以装下整个 MoE 权重的本地 GPU 上运行大模型
- 为 Open WebUI、Jan、SillyTavern 等应用提供本地推理端点
- 多用户同时访问的本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: RustingStrata is a pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. Experts
> L7: step and no ggml, and it has a chat page and an OpenAI-compatible server.
> L109: Run `rustingstrata` with no arguments, or double-click `rustingstrata.exe` on Windows. It starts a server on

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 27 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 831
    line [3, 10, 145, 195, 214, 226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 583, 644, 665, 712, 756]
```

2026-11-01 3 → 2026-12-06 756（+753）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a0cd52ac31f` · [字段定义](../../DATASET.md)*
