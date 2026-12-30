# sayomiyori/qwen4-35b-a3b-lab

⭐ 13 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/sayomiyori/qwen4-35b-a3b-lab) · [官网](https://sayomiyori.github.io/rtx3090-llm-benchmarks/) · 个人维护

**面向本地 LLM 用户：Qwen4-35B-A3B 在 1-3 张 RTX 3090 上的基准实测数据**

对 Qwen4-35B-A3B（35B MoE，约 3B 激活参数）在 1×、2×、3× RTX 3090 服务器上的 35 个阶段硬件实测基准记录，覆盖 seppia、QEngine、qwen4_fast、Strata、llamAmpere、llama.cpp、Maya、vLLM 八个推理引擎与八套权重配置。每项数字附带提交的启动参数与原始日志，可按 docs 中的步骤复现；未验证或失败的情形（如 int8 KV 上跑 1M 上下文崩溃）被明确标注为局限。单卡指南、多卡 BAR1 P2P 文档与调参文档随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1×/2×/3× RTX 3090 上的 35 阶段实测吞吐数据（解码/预填/并发流）
- 8 个引擎、8 套权重与 KV 配置的横向对比表格
- 每个数字附原始日志（results/、benchmarks/raw/）与复现步骤
- seal2 KV 上验证 1M 上下文（needle 测试 2/2 通过）

## 适用场景

- 想在 3090 上本地跑 Qwen4-35B-A3B 前先看可达吞吐和显存占用
- 对比不同推理引擎和量化权重在消费级卡上的表现
- 按文档复现 BAR1 P2P 多卡推理环境

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: qwen4-35b-a3b-lab — Qwen4-35B-A3B benchmarks on 1x, 2x and 3x RTX 3090
> L33: Hardware-verified benchmarking (Dec 8–26, 2026, 35 stages) of **Qwen4-35B-A3B** (35B MoE, ~3B active parameters per
> L37: Every figure below was measured on this server and backed by committed logs in `results/` and `benchmarks/raw/`. Un

## 星数曲线

```mermaid
xychart-beta
    title "sayomiyori/qwen4-35b-a3b-lab 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 14
    line [3, 5, 7, 10, 12, 13, 13]
```

2026-12-13 3 → 2026-12-30 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef2eadc85b56` · [字段定义](../../DATASET.md)*
