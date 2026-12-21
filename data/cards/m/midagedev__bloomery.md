# midagedev/bloomery

⭐ 85 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/midagedev/bloomery) · 组织维护 · 中文 README

**在单工作站/CPU+GPU 混合上运行超大 MoE 模型的本地推理服务器**

用 Rust 从 HTTP 服务器写到 CUDA/Metal 内核的 MoE 模型推理运行时：把路由专家自动切分到 GPU、主机内存与 NVMe，并根据路由统计在服务中动态提升热点专家驻留 GPU，从而服务超出显存甚至内存容量的 200B–816B 级 MoE 模型。以 drop-in llama-server 形式提供 OpenAI 与 Anthropic 兼容 API，支持 GGUF、NVFP4、MLX 4-bit 等格式直接加载、prompt 缓存与投机解码。预编译发布无需 CUDA toolkit 与 Rust 工具链，覆盖 Linux/WSL2、DGX Spark、Apple Silicon 与 Windows 预览版。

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

- 专家自动跨 GPU/内存/NVMe 切分，热点专家运行时驻留提升
- 提供 OpenAI 与 Anthropic 兼容 HTTP API，可直连 Claude Code
- 直接加载 GGUF / NVFP4 / MLX 4-bit，无需转换
- --recommend 按本机硬件排序适配模型并支持 dry-run

## 适用场景

- 在单张消费级 GPU 工作站上服务超出显存的 MoE 大模型
- 给 Claude Code 等 agent 工具接一个本地模型端点
- 在 Apple Silicon Mac 上通过 Metal 后端跑 Qwen 级模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run frontier MoE models larger than your GPU — on one workstation or a Mac.
> L55: - **Models larger than your VRAM — and larger than your RAM.** Routed experts split automatically across GPU, host 
> L58: - **Drop-in `llama-server` + persistent prompt cache.** Speaks OpenAI and Anthropic HTTP APIs and llama placement f

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 76 --> 86
    line [78, 77, 78, 80, 82, 83, 82, 83, 85, 85]
```

2026-11-22 78 → 2026-12-21 85（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cc98de8ce0ed` · [字段定义](../../DATASET.md)*
