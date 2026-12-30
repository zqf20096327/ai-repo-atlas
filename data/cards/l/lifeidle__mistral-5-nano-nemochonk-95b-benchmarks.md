# lifeidle/mistral-5-nano-nemochonk-95b-benchmarks

⭐ 16 · HTML · 推送 2026-12-28 · [GitHub](https://github.com/lifeidle/mistral-5-nano-nemochonk-95b-benchmarks) · [官网](https://lifeidle.github.io/mistral-5-nano-nemochonk-95b-benchmarks/) · 个人维护 · 中文 README

**Mistral 5 Nano 95B 模型的本地推理基准数据集**

面向 NemoChonk-Nano-95B-A7B 模型的公开基准仓库，汇总 107 条运行记录（含 29 条一手实测），按硬件/量化/引擎三维度编目，提供按显存档位选择引擎与量化路线的速查表、GGUF 保真度（KLD/Top-1/PPL）测量与单流解码速度对比，以双语图表和 data.json 原始数据形式发布于 GitHub Pages 站点；同协议组可直接比较，跨协议组仅作方向参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 107 条运行记录，按 L1 硬件 × L2 量化 × L3 引擎三标签编目
- 按显存档位（≤12GB 至 96GB/统一内存）给出推荐引擎与量化路线
- 量化保真度测量：KLD、Top-1、PPL 漂移
- 中英双语图表与逐条运行数据（BENCHMARKS.md / data.json）

## 适用场景

- 挑选显卡后查找该模型在此硬件上的可用引擎与量化方案
- 比较不同量化格式对该模型的保真度损失
- 查询各引擎在该模型上的单流解码速度实测值

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Mistral 5 Nano (NemoChonk-Nano-95B-A7B) Benchmark Matrix: Quantization x Hardware x Engine
> L27: > 107 runs (104 community/first-hand, 3 official/institutional); each carries three tags L1 hardware/VRAM x L2 quan
> L31: > Public "quant x hardware x engine" benchmarks for Mistral 5 Nano, using the same method as sister repo `lifeidle/

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/mistral-5-nano-nemochonk-95b-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-20 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7c44050d6045` · [字段定义](../../DATASET.md)*
