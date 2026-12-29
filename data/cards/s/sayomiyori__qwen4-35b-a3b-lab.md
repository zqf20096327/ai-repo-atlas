# sayomiyori/qwen4-35b-a3b-lab

⭐ 13 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/sayomiyori/qwen4-35b-a3b-lab) · [官网](https://sayomiyori.github.io/rtx3090-llm-benchmarks/) · 个人维护

**Qwen4-35B-A3B 在 1/3 张 RTX 3090 上的推理基准实测记录**

对 Qwen4-35B-A3B（35B MoE，约 3B 激活参数）在 3×RTX 3090 + EPYC + 503 GiB RAM 环境上的 21 阶段基准日志，覆盖 seppia、Strata、llama.cpp、Maya、vLLM、QEngine 六个引擎与五组权重/起草配置，记录每条启动参数。内容包括单卡解码速度、多卡批量与张量并行扩展、64K–1M 上下文深度、前缀缓存、采样 A/B 与 9 项 agent 任务评测，未复现的第三方声明被标注为限制而非能力。提供 docs 与 bench 目录下的复现步骤与原始日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个引擎 × 5 组权重的实测吞吐对比，逐 flag 记录
- 上下文深度数据：seal2 达 1M（974K needle 2/2），int8 KV 512K 稳定
- 9 项 agent 任务（代码生成/调试/多文件）串行与并发对照评测
- 第三方 1,039 tok/s 声明未复现的核查记录

## 适用场景

- 选购与配置 RTX 3090 跑本地大模型推理时参考实测数据
- 为多 agent 并发场景选择引擎与并行策略
- 复现同样的基准并核对自己的硬件配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: qwen4-35b-a3b-lab — Qwen4-35B-A3B benchmarks on 1x and 3x RTX 3090
> L30: Two days of benchmarking **Qwen4-35B-A3B** (35B MoE, ~3B active parameters, 20B n-gram table on NVMe/RAM) on my **3
> L34: Every number below was measured on this server. Unverified or unstable regimes — **1M context on `int8` KV** (crash

## 星数曲线

```mermaid
xychart-beta
    title "sayomiyori/qwen4-35b-a3b-lab 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 14
    line [3, 5, 7, 10, 12, 13, 13]
```

2026-12-13 3 → 2026-12-29 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e8863ce6061c` · [字段定义](../../DATASET.md)*
