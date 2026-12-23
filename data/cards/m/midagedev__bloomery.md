# midagedev/bloomery

⭐ 87 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**单工作站运行前沿 MoE 大模型的 GPU+CPU 混合推理服务器**

用 Rust 从 HTTP 层写到 CUDA/Metal 内核的本地推理服务器，作为 llama-server 的 drop-in 替换，暴露 OpenAI 与 Anthropic 兼容 API。核心机制是 MoE 专家在 GPU、主机内存与 NVMe 间自动分层放置，并按热专家动态驻留 GPU，支持加载超出显存的模型；直接读取 GGUF、NVFP4/MXFP4 safetensors 与 MLX 4-bit 目录，无需转换。面向本地运行前沿 LLM 的开发者和编码 agent 用户。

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

- MoE 专家跨 GPU/内存/NVMe 自动分层与热专家动态驻留
- OpenAI 与 Anthropic 兼容 HTTP API，可直接接入 Claude Code 等编码 agent
- 直接加载 GGUF、NVFP4/MXFP4、MLX 4-bit 目录，自动发现 mmproj 与推测草稿
- KV 量化（-ctk/-ctv）与 --output-lang 解码期文字脚本控制

## 适用场景

- 在单张显卡的工作站上运行超出显存容量的 MoE 大模型
- 为 Claude Code 或其他编码 agent 提供本地 API 后端
- Apple Silicon 上通过 Metal 服务量化大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run frontier LLMs on one workstation or a Mac — fast on-GPU, and larger than your VRAM.
> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 88
    line [77, 78, 80, 82, 83, 82, 83, 85, 87, 87]
```

2026-11-24 77 → 2026-12-23 87（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bf44ab86864a` · [字段定义](../../DATASET.md)*
