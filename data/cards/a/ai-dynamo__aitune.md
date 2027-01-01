# ai-dynamo/aitune

⭐ 295 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ai-dynamo/aitune) · [官网](https://docs.nvidia.com/aitune) · 组织维护

**NVIDIA 出品的 PyTorch 推理调优工具包，面向 NVIDIA GPU 自动选后端**

NVIDIA AITune 面向 NVIDIA GPU 上的 PyTorch 模型与流水线做推理调优：通过 inspect→wrap→tune→run/deploy 工作流，发现可调优的 nn.Module，评估后端候选（含 PTQ、kernel 选择、CUDA graphs），按吞吐/延迟策略做正确性检查与性能实测后选定实现。支持 JIT 运行时调优与 AOT 生成 .ait 工件，可部署到 Triton 或 Dynamo。安装需 Linux 环境、NVIDIA GPU 及匹配的 PyTorch/CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一可扩展 API 统一多个推理后端，支持自定义后端与调优策略
- 模块级候选评估：正确性检查 + 代表性输入上的性能测量
- JIT 运行时调优与 AOT 生成可复用 .ait 工件两种模式
- 生成 Triton 模型仓库或通过 Dynamo worker 部署

## 适用场景

- 为 Hugging Face/timm 模型在 NVIDIA GPU 上自动选择推理后端
- 通过 .ait 工件将调优后的流水线部署到 Triton/Dynamo
- 对 Stable Diffusion 等模型做吞吐/延迟预算导向的调优实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **NVIDIA AITune automates inference tuning for PyTorch models and pipelines on NVIDIA GPUs.**
> L8: It brings inference engines and acceleration techniques together under a single, extensible API. AITune combines
> L31: AITune combines these stages into a workflow for each model or pipeline:

## 星数曲线

```mermaid
xychart-beta
    title "ai-dynamo/aitune 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 289 --> 296
    line [290, 291, 292, 293, 292, 294, 295, 295]
```

2026-12-02 290 → 2027-01-01 295（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2aa912b791ec` · [字段定义](../../DATASET.md)*
