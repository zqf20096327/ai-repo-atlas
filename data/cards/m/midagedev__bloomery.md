# midagedev/bloomery

⭐ 85 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/midagedev/bloomery) · 组织维护

**单机混合 GPU+CPU 运行超显存 MoE 模型的推理服务器**

Rust 编写的 MoE 模型本地推理服务器，从 HTTP 层到 CUDA/Metal kernel 均为 Rust 实现。核心机制是将 routed experts 自动拆分到 GPU、主存与 NVMe，并依据运行时路由统计将热点专家提升驻留 GPU，从而在单工作站上服务超出显存/内存容量的模型。对外提供 OpenAI 与 Anthropic 兼容 HTTP API，支持 GGUF、NVFP4、MLX 等权重格式直接加载。预编译包不需 CUDA toolkit 与 Rust 工具链；源码构建另见文档。基准数字集中在 RTX 5090、DGX Spark、Apple Silicon 平台。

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

- 专家自动分布于 GPU/主存/NVMe，并按路由统计在线提升热点专家
- 兼容 OpenAI 与 Anthropic HTTP API 及 llama.cpp 放置参数（-ngl、--cpu-moe 等）
- 直接读取 GGUF、NVFP4/FP4-Local safetensors 与 MLX 4-bit 目录
- 提供 --recommend 按机器推荐模型与 dry-run 计划

## 适用场景

- 在单张显卡的工作站上运行超出显存容量的 MoE 模型
- 用本地模型替代云端 API 驱动 Claude Code 等 Agent 工具
- 在 Apple Silicon Mac 上通过 Metal 后端本地部署模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  A drop-in llama-server (OpenAI &amp; Anthropic API), written in Rust from the HTTP server down to the CUDA and Meta
> L55: - **Models larger than your VRAM — and larger than your RAM.** Routed experts split automatically across GPU, host 
> L58: - **Drop-in `llama-server` + persistent prompt cache.** Speaks OpenAI and Anthropic HTTP APIs and llama placement f

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 76 --> 86
    line [78, 77, 78, 80, 82, 83, 82, 83, 85, 85]
```

2026-11-19 78 → 2026-12-18 85（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `20c70de75722` · [字段定义](../../DATASET.md)*
