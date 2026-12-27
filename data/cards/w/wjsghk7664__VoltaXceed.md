# wjsghk7664/VoltaXceed

⭐ 20 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wjsghk7664/VoltaXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护

**面向 NVIDIA Volta (sm_70) GPU 的三层卸载 LLM 推理引擎**

以 C++20/CUDA 编写的独立推理引擎，专门面向 Tesla V100 与 Titan V（sm_70）显卡：内置 VTQ Tensor Core 内核与 VRAM↔RAM↔SSD 三层自动卸载，支持投机解码（DFlash2/DMTP/MTP）、MoE 架构与 44 种权重量化格式（含 GGUF）。通过 vx pull 从 Hugging Face 拉取预量化模型与草稿模型，提供 vx probe/env/plan 拓扑检查工具，并内建兼容 OpenAI/Anthropic/Ollama 的 HTTP 服务。仅支持 Linux x86_64（AVX2）、CUDA 12.8/12.9 与 R590 以下专有驱动，不面向通用 GPU 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 VRAM↔Pinned RAM↔SSD 自动卸载与 VTQ Tensor Core 内核
- 投机解码（DFlash2-B16/DMTP/原生 MTP）与预量化模型一键拉取（vx pull，SHA-256 校验）
- 兼容 OpenAI/Anthropic/Ollama 的 HTTP 服务端
- 支持 Qwen、Mistral 5、DeepSeek-V4.1-Flash 等 MoE 架构及多卡/双节点 RoCEv2 流水线

## 适用场景

- 在手头 V100/Titan V 集群上本地运行大参数 MoE 模型
- 显存不足以容纳整模时借助 SSD/RAM 分层卸载推理
- 用 OpenAI 兼容 API 在局域网内提供模型服务
- 复现 README 中给出的 V100 基准测试数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **VoltaXceed** is a standalone C++20/CUDA inference engine engineered specifically for **NVIDIA Volta (`sm_70`: Tesl
> L13: - **Speculation & Serving**: Speculative decoding (`DFlash2-B16` / `DMTP` / Native `MTP`), prompt-aware `--lang-gua
> L89: VoltaXceed is intentionally specialized for Volta (`sm_70`) rather than a general-purpose framework:

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/VoltaXceed 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 21
    line [10, 14, 18, 20, 20]
```

2026-12-21 10 → 2026-12-27 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e3d56d972cd9` · [字段定义](../../DATASET.md)*
