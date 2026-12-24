# midagedev/bloomery

⭐ 88 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护 · 中文 README

**本地 MoE 推理服务器：在单工作站/Mac 上运行超显存大小的前沿 LLM**

纯 Rust 编写的推理服务器，提供与 llama-server 兼容的 OpenAI 与 Anthropic API。核心机制是将 MoE 专家自动分层到 GPU、主机内存与 NVMe，并动态把热点专家提升到 GPU；支持 GGUF、NVFP4/MXFP4 safetensors 与 MLX 4-bit 目录直接加载，内置 KV 量化、投机解码与多槽并发服务。可对接 Claude Code、coding agent 与任意 OpenAI 客户端；AMD GPU 暂不支持，贡献与 issue 接受英文或韩文。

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

- MoE 专家跨 GPU/内存/NVMe 分层放置与热点专家动态驻留
- OpenAI/Anthropic 双 API，drop-in 替换 llama-server
- 直接加载 GGUF、NVFP4/MXFP4 safetensors、MLX 4-bit，无需转换
- 多槽并发（--parallel auto）与 NVMe 分页、双 NVMe 镜像分片

## 适用场景

- 在单张消费级 GPU 的工作站上运行超出显存容量的 MoE 大模型
- 为 Claude Code 或 coding agent 提供本地 API 后端
- 在 Apple Silicon Mac 上通过 MLX/Metal 运行 35B 级模型
- 需要多槽并发提供本地 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Routed MoE experts automatically tier across GPU, host RAM, and N

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 76 --> 89
    line [77, 78, 80, 82, 83, 82, 83, 85, 87, 88]
```

2026-11-25 77 → 2026-12-24 88（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c725d082ce19` · [字段定义](../../DATASET.md)*
