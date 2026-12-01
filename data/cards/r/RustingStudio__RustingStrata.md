# RustingStudio/RustingStrata

⭐ 549 · Rust · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/RustingStudio/RustingStrata) · 组织维护

**为本地用户运行的纯 Rust GGUF 推理引擎，支持超出显存的 MoE 模型**

以 Rust 编写的 GGUF 模型推理引擎，面向无法完整放入显存的 MoE 模型：CUDA 内核经 NVRTC 运行时编译，同一内核可跑 Vulkan；放不进显存的专家在 CPU 上运行并按路由自适应放置。提供终端聊天、聊天页面与兼容 OpenAI/Anthropic 的 API 服务器，支持并行批量解码、MTP 草稿、MCP 工具、LoRA 与图像输入。安装提供 Windows/Linux 脚本、AUR 包与 cargo 构建，另有 HIP 后端（实验性）。README 中性能数据为自报基准对比。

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

- 纯 Rust 实现，CUDA 内核经 NVRTC 运行时编译并可在 Vulkan 运行
- 超出显存的专家放置到 CPU 并按路由自适应调整
- 兼容 OpenAI 与 Anthropic 的 API 服务器及 MCP 工具
- 支持 CUDA、Vulkan、HIP 三种 GPU 后端

## 适用场景

- 在 12 GB 显卡上本地运行无法放入显存的 MoE GGUF 模型
- 给 Open WebUI、SillyTavern 等应用提供本地 OpenAI 兼容接口
- 在单机上以批量解码方式为多个并发用户提供服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A pure-Rust inference engine for GGUF models, built for MoE models that do not fit in VRAM. The CUDA kernels are
> L95: your models folder. Any app that takes an OpenAI-compatible address (Open WebUI, Jan, SillyTavern, code editors) ca
> L115: - USAGE.md: flags, the chat page and MCP tools, the OpenAI and Anthropic APIs, prompt caching,

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingStrata 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 0 --> 603
    line [3, 10, 145, 195, 214, 226, 228, 230, 249, 260, 267, 285, 292, 310, 330, 360, 395, 443, 495, 525, 537, 549, 549]
```

2026-11-01 3 → 2026-12-01 549（+546）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d2c31bb3e0b1` · [字段定义](../../DATASET.md)*
