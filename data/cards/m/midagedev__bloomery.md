# midagedev/bloomery

⭐ 85 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**单机混合 GPU+CPU 推理运行时：在工作站上服务超显存的 MoE 大模型**

Rust 编写的本地推理服务器，从 HTTP 层到 CUDA/Metal 内核均为 Rust 实现，定位为 llama-server 的 drop-in 替换，提供 OpenAI 与 Anthropic 兼容 API。核心机制是 MoE 专家自动分布到 GPU、内存与 NVMe，并根据路由统计将热点专家动态提升至 GPU。直接读取 GGUF、NVFP4/FP4-Local safetensors 与 MLX 4-bit 目录，无需格式转换。预编译发行版不需要 CUDA toolkit 与 Rust 工具链；提供 prompt cache、模型推荐（--recommend）与终端实时监控界面。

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

- MoE 专家自动拆分至 GPU/内存/NVMe 并动态提升热点专家
- OpenAI 与 Anthropic HTTP API 兼容，可直接接入 Claude Code 等客户端
- 直接读取 GGUF / NVFP4 / MLX 4-bit，无需转换
- 支持 CUDA（含 DGX Spark sm_121a）与 Apple Silicon Metal 后端

## 适用场景

- 在单张消费级 GPU 工作站上运行超出显存容量的 MoE 模型
- 为 Claude Code / OpenAI 客户端提供本地模型端点
- 在 Apple Silicon Mac 上通过 Metal 运行量化模型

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83f97d666f0d` · [字段定义](../../DATASET.md)*
