# midagedev/bloomery

⭐ 85 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/midagedev/bloomery) · 组织维护

**单工作站运行超大 MoE 模型的混合 GPU+CPU 推理服务器**

以 Rust 编写（含 CUDA 与 Metal 内核）的 MoE 模型推理服务器，提供与 llama-server 兼容的 OpenAI/Anthropic HTTP API。核心机制是把路由专家自动拆分到 GPU、主存与 NVMe，并在服务中按路由统计将热点专家提升到 GPU，从而在单卡工作站上服务超过显存和内存容量的模型；支持 GGUF、NVFP4、MLX 4-bit 等检查点格式直接加载，内置 prompt 缓存、推测解码与专家推荐选项。预编译版无需 CUDA toolkit 或 Rust 工具链，覆盖 Linux/WSL2、DGX Spark、Apple Silicon 与 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家自动拆分 GPU/主存/NVMe 并按路由热度动态驻留 GPU
- 直接读取 GGUF、NVFP4、MLX 4-bit 检查点，无需转换
- OpenAI 与 Anthropic API 兼容，支持 llama.cpp 风格放置参数
- 预编译发布无需 CUDA toolkit 与 Rust 工具链

## 适用场景

- 在单张 GPU 的工作站上运行参数量超过显存的 MoE 大模型
- 为 Claude Code 等编码 Agent 提供本地模型后端
- 在 Apple Silicon Mac 上通过 Metal 后端本地服务模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  A drop-in llama-server (OpenAI &amp; Anthropic API), written in Rust from the HTTP server down to the CUDA and Meta
> L58: - **Drop-in `llama-server` + persistent prompt cache.** Speaks OpenAI and Anthropic HTTP APIs and llama placement f
> L130: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 76 --> 86
    line [78, 77, 78, 80, 82, 83, 82, 83, 85, 85]
```

2026-11-20 78 → 2026-12-19 85（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3afc33c89fd3` · [字段定义](../../DATASET.md)*
