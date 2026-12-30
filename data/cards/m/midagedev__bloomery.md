# midagedev/bloomery

⭐ 90 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**本地运行 MoE 大模型的 Rust 推理服务器，兼容 llama-server**

用 Rust 编写（含 CUDA/Metal 内核）的混合 GPU+CPU 推理服务器，作为 llama-server 的直接替代，对外提供 OpenAI 与 Anthropic API。将专家分布到 GPU、系统内存与 NVMe，使可运行模型的规模超过显存；支持 GGUF、NVFP4、MXFP4、MLX 4-bit 等格式直接加载，内置提示缓存与压缩 K/V 缓存，支持多槽并发与多模态模型。面向想在工作站或 Mac 上跑前沿 MoE 模型并接入编码 agent 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家自动分布到 GPU/RAM/NVMe，可运行超出显存的模型
- 提供 OpenAI 与 Anthropic API，可直接对接 Claude Code 等编码 agent
- 支持 GGUF、NVFP4、MXFP4、MLX 4-bit 文件夹原地加载，无需转换
- 压缩 K/V 缓存（-ctk/-ctv）与多槽并发 serving

## 适用场景

- 在单台工作站上运行超出显存容量的 MoE 大模型
- 为 Claude Code 或其他编码 agent 提供本地 API 后端
- 在 Apple Silicon Mac 上以 Metal 运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run frontier LLMs on one workstation or a Mac — fast on-GPU, and larger than your VRAM.
> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Experts are spread over the GPU, system RAM and NVMe by themselve

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 79 --> 91
    line [80, 82, 83, 82, 83, 85, 87, 88, 89, 90]
```

2026-12-01 80 → 2026-12-30 90（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3388c1920c2d` · [字段定义](../../DATASET.md)*
