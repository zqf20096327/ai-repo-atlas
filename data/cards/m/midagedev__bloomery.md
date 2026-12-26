# midagedev/bloomery

⭐ 88 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**工作站/Mac 上运行超大 MoE 模型的推理服务器，兼容 llama-server API**

用 Rust 编写（含 CUDA 与 Metal 内核）的混合 GPU+CPU 推理服务器，提供 llama-server 兼容的 OpenAI 与 Anthropic API。核心机制：将 MoE 专家分布在 GPU、系统内存与 NVMe 上，活跃专家动态调入 GPU；支持 GGUF/NVFP4/MXFP4/MLX 4-bit 格式直接加载、多槽并发、跨轮提示缓存与压缩 K/V 缓存。限制：NVIDIA sm_86+ 或 Apple Silicon，AMD GPU 不支持；macOS 需 26.2+。面向想在工作站本地运行并服务大模型的开发者。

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

- 专家分布 GPU/RAM/NVMe，可运行超过 VRAM 容量的模型
- 兼容 OpenAI 与 Anthropic API 的 llama-server 替代入口
- GGUF/NVFP4/MXFP4/MLX 4-bit 检查点原样加载，无需转换
- 多槽并发服务与跨轮提示缓存、压缩 K/V 缓存

## 适用场景

- 在单张显卡的工作站上运行超出显存的大 MoE 模型
- 给 Claude Code 或编码 agent 提供本地 API 后端
- Mac（Apple Silicon）上通过 Metal 本地部署推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Experts are spread over the GPU, system RAM and NVMe by themselve
> L49: - **Built for coding agents.** OpenAI and Anthropic APIs, a prompt cache that lasts across turns, and a compressed 

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 77 --> 89
    line [78, 80, 82, 83, 82, 83, 85, 87, 88, 88]
```

2026-11-27 78 → 2026-12-26 88（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `245ee8c7dcbe` · [字段定义](../../DATASET.md)*
