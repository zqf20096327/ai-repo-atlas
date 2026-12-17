# Megla123/Scream-P100

⭐ 124 · Cuda · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上跑大 MoE 模型的自研推理引擎集**

针对 NVIDIA Tesla P100（Pascal, sm_60）旧卡优化的 LLM 推理工程：包含移植自 Strata 的双卡分层拆分引擎，以及从零编写的 q4e（Qwen4-35B-A3B 多会话并发）与 ink2（Inkling 2 Mini）引擎，各带自研 CUDA 内核与 GGUF 读取器。通过 MTP 草稿层与 prompt lookup 加速，专家权重从 RAM 经 PCIe 流式换入；默认逐步校验保持 bit 级一致。输出 OpenAI 兼容 API，需 Linux、双 P100 与 CUDA 12。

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

- strata-split-2 / q4e / ink2 / engine-hy4 四个引擎，其中三个为自研
- MTP 草稿层加 prompt lookup 双起草机制
- 无 NVLink/P2P，经 pinned host memory 交换数据
- tune/check.py 与 tune/tune.py 提供本机瓶颈检测与开关测量

## 适用场景

- 用退役 P100 组建本地 LLM 推理服务器
- 在 16GB 显存卡上通过专家流式换入运行 125B/145B 级 MoE 模型
- 单机同时服务多个对话（q4e 四路并发）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L57: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B and for serving severa
> L111: - 🖼️ **Pictures, contexts of 524,288 tokens (786,432 for Qwen4-35B-A3B) and an OpenAI-compatible API** through Str
> L116: You need Linux, two Tesla P100 16 GB and CUDA 12 (requirements). Each `/data/...` below is any folder.

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 135
    line [8, 9, 12, 14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124]
```

2026-11-20 8 → 2026-12-17 124（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7ffaf3ff830f` · [字段定义](../../DATASET.md)*
