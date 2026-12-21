# midagedev/bloomery

⭐ 85 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**单工作站运行 MoE 大模型的 GPU+CPU 混合推理服务器**

以 Rust 编写（含 CUDA/Metal 内核）的本地推理运行时，以 drop-in llama-server 形式提供 OpenAI 与 Anthropic 兼容 API。核心机制是将 MoE 专家自动分层到 GPU、主机内存与 NVMe，并动态将热点专家驻留 GPU，使模型可超出显存运行；支持 GGUF、NVFP4/MXFP4、MLX 4-bit 格式的零转换加载，提供多槽并发、prompt 缓存与朝鲜语解码约束。限制：AMD GPU 尚不支持，需 NVIDIA sm_86+ 或 Apple Silicon。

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

- MoE 专家跨 GPU/RAM/NVMe 分层，运行超出显存的模型
- drop-in llama-server，提供 OpenAI 与 Anthropic 兼容 API
- 直接加载 GGUF、NVFP4/MXFP4 safetensors、MLX 4-bit，无需转换
- 安装脚本免 CUDA toolkit 与 Rust 工具链，自动适配 GPU/内存/NVMe

## 适用场景

- 在单台工作站或 Mac 上运行超出显存容量的 MoE 大模型
- 为 Claude Code 或编码 agent 提供本地 OpenAI/Anthropic API 后端
- 以多槽并发方式同时服务多个模型请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Routed MoE experts automatically tier across GPU, host RAM, and N
> L49: - **Built for real coding agents & clean Korean.** Drop-in OpenAI/Anthropic HTTP APIs, persistent host-RAM prompt c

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `60b7004b3686` · [字段定义](../../DATASET.md)*
