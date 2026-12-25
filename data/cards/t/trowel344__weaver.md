# trowel344/weaver

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/trowel344/weaver) · 个人维护

**本地 MoE 大模型推理引擎：热专家驻显存、其余从 NVMe 流式读取**

用 Rust + CUDA 编写的 MoE 模型推理引擎，将高频使用的专家权重驻留 VRAM，其余专家从 NVMe SSD 流式读取并与计算重叠，使超出内存与显存总量的模型可本地运行。提供安装脚本、cargo 源码构建与 CLI 聊天界面，支持从 Hugging Face 拉取 safetensors 模型。仅支持 Linux x86_64（AVX2），GPU 构建需 RTX 30 系及更新，且只需 NVIDIA 驱动、无需 CUDA toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻 VRAM + NVMe 流式读取的专家分页机制
- 提供安装脚本与 cargo 源码构建（无 nvcc 时构建 CPU 版）
- weaver pull 从 Hugging Face 拉取任意 safetensors 模型
- --ctx 支持长上下文，空闲 RAM 可作专家缓存

## 适用场景

- 在 8 GB 显存的笔记本 GPU 上运行 35B MoE 模型
- 本地长上下文对话（最高示例 98k tokens）
- 无 GPU 的机器用 CPU 构建运行 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run mixture-of-experts models that are bigger than your RAM and VRAM. Weaver keeps the
> L11: Rust + CUDA, zero dependencies, Linux.
> L23: otherwise. It needs only the NVIDIA driver, not the CUDA toolkit.

## 星数曲线

```mermaid
xychart-beta
    title "trowel344/weaver 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5622db32b09c` · [字段定义](../../DATASET.md)*
