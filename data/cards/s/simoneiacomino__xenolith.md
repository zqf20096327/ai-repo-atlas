# simoneiacomino/xenolith

⭐ 43 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/simoneiacomino/xenolith) · 个人维护

**面向 Intel 核显的本地 LLM 推理引擎，专注 Gemma 4 QAT**

纯 C 编写的推理引擎，在 Linux 上通过 Level Zero 驱动 Intel Xe 架构集成显卡，当前针对 Gemma 4 26B-A4B QAT 的 GGUF 模型。核心机制是按计算阶段分工：prefill 用 GPU 并行、decode 用 CPU，以适应 CPU/GPU 共享内存且带宽有限的笔记本平台。提供安装脚本、chat CLI、自定义有状态会话协议及配套客户端（Xenopi、CodeXe）。限制：仅支持列表内设备 ID、不支持独显、单机单用户场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- prefill 走 GPU、decode 走 CPU 的混合执行设计
- 按 GPU device ID 精确跟踪兼容性（tested/untested 矩阵）
- 有状态会话协议，支持增量追加消息与 prefill 进度感知
- Arc B390 上使用 Intel XMX 矩阵引擎

## 适用场景

- 在带 Intel 核显的笔记本上本地运行 Gemma 4 26B-A4B QAT 模型
- 为自建 agent harness 接入会话感知的本地推理后端
- 在 32GB 共享内存平台上做 prefill/decode 分相优化实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Xenolith is a pure C inference engine for Intel integrated GPUs on Linux, currently focused on Gemma 4 26B-A4B QAT.
> L35: We know that prefill is mostly compute-bound and decode is bandwidth-bound, so it makes sense to exploit the GPU pa

## 星数曲线

```mermaid
xychart-beta
    title "simoneiacomino/xenolith 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-30", "2026-12-07"]
    y-axis "stars" 33 --> 44
    line [34, 35, 36, 37, 38, 40, 41, 43, 43]
```

2026-11-07 34 → 2026-12-07 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `52b705ba8eb9` · [字段定义](../../DATASET.md)*
