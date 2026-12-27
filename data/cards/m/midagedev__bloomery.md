# midagedev/bloomery

⭐ 89 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**在单工作站/Mac 上混合 GPU+CPU 运行 MoE 大模型的推理服务**

用 Rust（含 CUDA 与 Metal 内核）编写的 MoE 模型推理引擎，以 llama-server 替身形式提供 OpenAI 与 Anthropic 兼容 API。核心机制：专家张量自动分布于 GPU、内存与 NVMe，活跃专家动态驻留 GPU，从而在显存之外运行更大的模型；支持 GGUF/NVFP4/MXFP4/MLX 4-bit 文件原位加载、跨轮 prompt cache、压缩 K/V cache 与多槽并发。限制：尚不支持 AMD GPU，Ling 模型暂不支持图像与 Spark 节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家自动分布于 GPU/RAM/NVMe，活跃专家动态上卡
- GGUF、NVFP4/MXFP4、MLX 4-bit 文件免转换原位加载
- 提供 OpenAI 与 Anthropic Messages 兼容 API，跨轮 prompt cache 与压缩 K/V cache
- install.sh 安装无需 CUDA toolkit 与 Rust 工具链，自动适配机器

## 适用场景

- 在工作站或 Mac 上运行超过显存容量的 MoE 模型
- 为 Claude Code 等编码 agent 提供本地 API 后端
- 单卡同时服务多个并发会话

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
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 77 --> 90
    line [78, 80, 82, 83, 82, 83, 85, 87, 88, 89]
```

2026-11-28 78 → 2026-12-27 89（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4925d4924e5e` · [字段定义](../../DATASET.md)*
