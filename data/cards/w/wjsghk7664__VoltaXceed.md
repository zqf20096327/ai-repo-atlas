# wjsghk7664/VoltaXceed

⭐ 30 · Cuda · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wjsghk7664/VoltaXceed) · [官网](https://wjsghk7664.github.io/CUDAXceed/) · 个人维护 · 中文 README

**面向 NVIDIA Volta sm_70（V100/Titan V）的三层卸载 LLM 推理引擎**

从上游 CUDAXceed v1.0.0 确定性导出的派生仓库，专门针对 Volta sm_70 架构（Tesla V100 SXM2/PCIe、Titan V）。以 C++20/CUDA 实现三层（VRAM/RAM/NVMe）零交换多 GPU 卸载、多种无损投机解码（DFly2.1/DSpark/DFlash-2/MTP），支持 MoE 与 Dense/VLM 模型，提供 vx、vx-serve 等 CLI 与 OpenAI/Anthropic/Ollama 风格 HTTP 服务。需自备 CUDA 12.8/12.9 工具链从源码 CMake 编译，README 附实测基准表与 131 个预量化 HuggingFace 检查点清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 VRAM↔RAM↔NVMe 零交换多 GPU 卸载
- 多种无损投机解码（DFly2.1/DSpark/DFlash-2/Native MTP）
- 单条 vx CLI 运行 MoE/Hybrid 与 Dense/VLM 模型套件
- 提供 OpenAI/Anthropic/Responses/Ollama HTTP 服务

## 适用场景

- 在 Tesla V100/Titan V 上运行大参数 MoE 模型
- 显存不足时通过内存与 NVMe 分层卸载继续推理
- 以 OpenAI 兼容 HTTP 接口对外提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Specialized derivative repository deterministically exported from upstream **CUDAXceed v1.0.0** (`CX_ARCH_PACKS=vol
> L22: - **3-Tier `VRAM ↔ RAM ↔ NVMe` & Lossless Speculative Decoding**: Zero-swap multi-GPU offload, `DFly2.1` / `DSpark`
> L29: |**Target Architecture**|**Volta (`sm_70`)** — Tesla V100 SXM2/PCIe (16GB / 32GB), Titan V|

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/VoltaXceed 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 32
    line [10, 14, 18, 20, 27, 30]
```

2026-12-21 10 → 2027-01-01 30（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0c0bb6a0b86e` · [字段定义](../../DATASET.md)*
