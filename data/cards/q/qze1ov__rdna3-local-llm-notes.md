# qze1ov/rdna3-local-llm-notes

⭐ 3 · Shell · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/qze1ov/rdna3-local-llm-notes) · 个人维护

**在 2×RX 7900 XTX 上运行本地 LLM 的基准与配置笔记**

以笔记形式记录在双 RX 7900 XTX (RDNA3/gfx1100) 主机上运行本地 LLM 的实测数据与可用配置：覆盖约 30 个模型的 64K 测试、llama.cpp HIP/Vulkan/RPC、rdna-boosts 与 Avalon/Strata 分支的对比基准、量化质量 KLD 测量、长上下文（256K–1M）needle 与多跳推理检查、并发吞吐和失败案例（Known issues）。含数据原始日志与脚本，面向在 AMD GPU 上自建本地推理环境的用户，另提供俄语版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2×RX 7900 XTX (gfx1100) 上的多引擎对比基准（HIP/Vulkan/rdna-boosts/Strata/Avalon）
- 256K–1M 长上下文 needle 与多跳推理检查及冷预_fill 时间记录
- 量化质量 KLD 测量与 HumanEval 结果表
- 记录失败配置（OOM、RPC 限速、RADV 4 GiB 缓冲限制）

## 适用场景

- 为 RDNA3 显卡挑选本地可跑的模型量化与引擎配置
- 配置长上下文（512K/1M）推理参数
- 查找 gfx1100 上 FA bug、GPU 空转等已知问题的修复方案

## 场景标签

`模型评测` `模型量化` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L1: # rdna3-local-llm-notes
> L5: Focus: decode speed, prompt processing, **long context (256K → 1M)**, quant quality and multi-user throughput.
> L9: > All numbers come from our own runs (November 2026). Each table says whether it shows **medians** (6 samples, inter

## 星数曲线

```mermaid
xychart-beta
    title "qze1ov/rdna3-local-llm-notes 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-04 4 → 2026-12-11 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `08ae460df5ea` · [字段定义](../../DATASET.md)*
