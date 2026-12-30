# midagedev/bloomery

⭐ 90 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/midagedev/bloomery) · 组织维护

**单工作站运行 MoE 大模型的 Rust 推理服务器，兼作 llama-server**

用 Rust 从 HTTP 层写到 CUDA/Metal 内核的混合 GPU+CPU 推理引擎，定位为 llama-server 的直接替换，提供 OpenAI 与 Anthropic 两种 API。核心机制是按热度把专家张量在 GPU、系统内存与 NVMe 之间自动分配，使可运行模型超过显存容量；直接读取 GGUF、NVFP4/MXFP4、MLX 4-bit 目录，无需转换。支持多槽并发、跨轮提示缓存、压缩 K/V 缓存与图像输入。提供安装脚本、Homebrew、Docker、Windows 预览包与源码构建文档。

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

- 混合 GPU+RAM+NVMe 专家分配，可运行超出显存的模型
- 提供 OpenAI 与 Anthropic Messages 双 API，兼容现有客户端与编码 agent
- GGUF/NVFP4/MXFP4/MLX 4-bit 原样加载，无需转换
- 多槽并发、跨轮提示缓存与压缩 K/V 缓存（-ctk/-ctv）

## 适用场景

- 在单张消费级 GPU 工作站上运行超出显存容量的 MoE 模型
- 给 Claude Code 或编码 agent 提供本地推理后端
- 用 Docker 在 Linux 服务器上部署多槽并发 LLM 服务
- 在 Apple Silicon 上以 Metal 运行量化模型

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ec028ef1e189` · [字段定义](../../DATASET.md)*
