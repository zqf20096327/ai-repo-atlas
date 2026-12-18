# Megla123/Scream-P100

⭐ 134 · Cuda · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两张退役 Tesla P100 上运行大 MoE 模型的自研推理引擎集**

针对 NVIDIA Tesla P100（Pascal, sm_60）双卡环境的本地 LLM 推理项目：包含三个从零编写的 CUDA 引擎（q4e、ink2、engine-hy4）以及 Strata 分层引擎的 P100 移植版，读取 GGUF/NVFP4 格式模型，通过 Strata v0.2.9 服务器提供 OpenAI 兼容 API。支持多路并发聊天、MTP 草稿层与 prompt lookup 投机解码、图片输入。运行前提为 Linux、两张 P100 16 GB、CUDA 12 及 64-96 GB 内存；提供 setup.sh/run.sh 脚本与调优检测工具。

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

- 三个从零编写的 CUDA 引擎（q4e/ink2/engine-hy4）与 Strata 分层引擎 P100 移植版
- MTP 草稿层加 prompt lookup 的投机解码，支持四路并发聊天
- 通过 Strata v0.2.9 服务器提供 OpenAI 兼容 API 与图片读取
- tune/check.py 与 tune/tune.py 提供瓶颈检测与参数测量

## 适用场景

- 在两张 Tesla P100 上本地运行 35B-145B 级 MoE 模型
- 本地搭建 OpenAI 兼容 API 服务多路并发聊天
- 验证旧卡（sm_60）上的推理内核与投机解码方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: API: OpenAI-compatible
> L60: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B, for one conversation 
> L134: - 🖼️ **Pictures, contexts of 524,288 tokens (786,432 for Qwen4-35B-A3B) and an OpenAI-compatible API** through Str

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 146
    line [8, 9, 12, 14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134]
```

2026-11-20 8 → 2026-12-18 134（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c77036fc4150` · [字段定义](../../DATASET.md)*
