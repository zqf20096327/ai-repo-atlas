# midagedev/bloomery

⭐ 87 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/midagedev/bloomery) · 组织维护

**单机运行超大 MoE 模型的 Rust 推理服务器，兼容 llama-server API**

以 Rust 实现的本地 LLM 推理引擎，从 HTTP 层到 CUDA 与 Metal 内核均为自有实现，定位为 llama-server 的即插即换替代。核心机制是把 MoE 专家在 GPU、主机内存与 NVMe 之间自动分层放置，并按访问热度动态提升常驻专家，从而在单张工作站显卡上运行超出显存容量的模型。直接加载 GGUF、NVFP4/MXFP4 safetensors 与 MLX 4-bit 目录，提供 OpenAI 与 Anthropic 兼容 HTTP API、多槽并发、KV 缓存量化与提示缓存管理。支持 Linux/WSL2、DGX Spark、Apple Silicon 与 Windows 预览版。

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

- MoE 专家在 GPU/RAM/NVMe 自动分层并动态提升热专家
- Drop-in OpenAI 与 Anthropic API（llama-server 兼容）
- 直接加载 GGUF / NVFP4 / MXFP4 / MLX 4-bit，零转换
- Hadamard 旋转 KV 缓存量化（-ctk/-ctv）与多槽并发

## 适用场景

- 在单张消费级显卡的工作站上运行超过显存容量的 MoE 模型
- 为 Claude Code 或其他编码 agent 提供本地 OpenAI/Anthropic API 后端
- 在 Apple Silicon 上通过 Metal 运行 MLX 4-bit 量化模型
- 对同一模型提供多槽并发服务并管理会话缓存释放

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run frontier LLMs on one workstation or a Mac — fast on-GPU, and larger than your VRAM.
> L46: - **Run models larger than your VRAM (and RAM).** Routed MoE experts automatically tier across GPU, host RAM, and N
> L127: - **GPUs supported:** NVIDIA (`sm_86+`, driver R580+ / CUDA 13) and Apple Silicon Metal (macOS 26.2+). AMD GPUs ar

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aa4175f1b4fe` · [字段定义](../../DATASET.md)*
