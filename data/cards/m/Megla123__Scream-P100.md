# Megla123/Scream-P100

⭐ 67 · Cuda · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**让两张退役 Tesla P100 跑大型 MoE 模型的推理方案**

在两张 Tesla P100 16GB（sm_60）上运行大型 MoE 模型的推理项目：包含移植自 Strata 的分层引擎 strata-split-2、自研的 Inkling 2 引擎 ink2（含 CUDA kernel、GGUF 读取器与服务器），通过 MTP 草稿层与 prompt lookup 加速解码，专家权重从 RAM 经 PCIe 流式载入。提供 OpenAI 兼容 API、调优脚本与基准测试，面向想在旧显卡上本地部署 LLM 的用户。需要 Linux、CUDA 12 与大容量 RAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个引擎：移植的 strata-split-2 与从零编写的 ink2（自研 CUDA kernel 与服务器）
- OpenAI 兼容 API（Strata v0.2.9 服务器提供）
- MTP 草稿层与 prompt lookup 双草稿加速，支持图片输入
- tune/check.py 与 tune/tune.py 用于探测机器瓶颈与测量参数

## 适用场景

- 在退役 P100 上本地运行大型 MoE 模型
- 通过 OpenAI 兼容 API 接入本地模型
- 在低显存条件下运行 512k-768k 长上下文

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: API: OpenAI-compatible
> L50: |**`strata-split-2`** (`engine/`)|A port of Strata's all-cards split engine (from sFNX) to the P100, served by Stra
> L103: bash run.sh /data/qwen4-35b                      # OpenAI-compatible API on http://127.0.0.1:8080/v1 after about a

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3 --> 72
    line [8, 9, 12, 14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67]
```

2026-11-20 8 → 2026-12-07 67（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `71cb3424144f` · [字段定义](../../DATASET.md)*
