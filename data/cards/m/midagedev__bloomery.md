# midagedev/bloomery

⭐ 88 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**单工作站跑大 MoE 模型的 Rust 推理服务器，兼容 llama-server**

用 Rust 从 HTTP 层写到 CUDA/Metal 内核的本地 LLM 推理服务器，定位为 llama-server 的即插即用替代接口，提供 OpenAI 与 Anthropic 两种 HTTP API。核心机制是把 MoE 专家按热度在 GPU 显存、主机内存与 NVMe 间分层放置并动态驻留，使超过显存的模型可在单机运行；直接加载 GGUF、NVFP4/MXFP4 safetensors 与 MLX 4-bit 目录而无需转换。预编译二进制分发，安装无需 CUDA toolkit 或 Rust 工具链，但运行需 NVIDIA GPU（sm_86+）或 Apple Silicon。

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

- MoE 专家跨 GPU/RAM/NVMe 分层与热点专家动态晋升
- 提供 OpenAI 与 Anthropic Messages 兼容 HTTP API
- 直接加载 GGUF/NVFP4/MXFP4/MLX 目录，零转换
- KV 量化（-ctk/-ctv）与 --output-lang ko 韩文解码约束

## 适用场景

- 在单张消费级 GPU 工作站上运行超出显存容量的 MoE 大模型
- 为 Claude Code 或编码 agent 提供本地 OpenAI/Anthropic API 后端
- 在 Apple Silicon Mac 上通过 Metal 运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Routed MoE experts automatically tier across GPU, host RAM, and N
> L105: |**Linux x86-64 / WSL2**|AVX2 CPU, glibc ≥ 2.34, NVIDIA cc ≥ 8.6, driver R580+ (CUDA 13)|`install.sh` *(auto-picks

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9da2223a86de` · [字段定义](../../DATASET.md)*
