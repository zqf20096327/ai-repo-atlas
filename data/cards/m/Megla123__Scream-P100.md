# Megla123/Scream-P100

⭐ 149 · Cuda · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Megla123/Scream-P100) · 组织维护

**在两块退役 Tesla P100 上跑大 MoE/稠密模型的本地推理引擎集**

项目为两张 Tesla P100 16 GB 编写多个推理引擎（q4e、ink2、mg、m5n、strata-split-2、engine-hy4，其中五个从零编写），用于运行 Qwen4-35B-A3B、Inkling 2 Mini、Muse Glimmer 1.5、Mistral 5 Nano 等大参数 MoE 与稠密模型，并给出各模型在本机上的读写 tok/s 实测表。通过 build.sh/setup.sh/run.sh 一键构建运行，提供 OpenAI 兼容 API、多路并发与最高 1M 上下文；另有针对 M40、P40、P5000、MI25 等显卡的构建。数值精度默认以与前序构建 KL 0 为准，有损开关默认关闭。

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

- 六个引擎中五个为 P100 从零编写的 CUDA 引擎与内核
- 提供 OpenAI 兼容 API，支持图片与工具调用、最多四路并发聊天
- 64 GB 内存下支持最高 786,432 token 上下文，Muse Glimmer 1.5 达 1M
- 附 tune/check.py、tune/tune.py、bench/bench.py 等调优与基准工具

## 适用场景

- 在退役的 Tesla P100 等老显卡上本地运行大参数 MoE 模型
- 通过 OpenAI 兼容 API 在本地提供多路聊天服务
- 复现并对比不同引擎配置在特定显卡上的推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: API: OpenAI-compatible
> L37:  - an OpenAI-compatible API, pictures and tool calls;
> L118: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B, for one conversation

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1 --> 162
    line [14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149]
```

2026-11-23 14 → 2026-12-22 149（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8d5aa2a41198` · [字段定义](../../DATASET.md)*
