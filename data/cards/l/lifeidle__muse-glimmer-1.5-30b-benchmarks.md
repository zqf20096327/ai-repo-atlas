# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 42 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理基准数据集：跨硬件选引擎与量化**

面向 Muse Glimmer 1.5 30B 模型的公开基准矩阵，收录 142 条运行记录（135 条社区一手数据、7 条官方/机构数据），按显存档位×量化方式×推理引擎三个维度组织，覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/Google TPU 等硬件，记录单流解码速度、KLD/Top-1/PPL 保真度指标与逐条数据来源。提供按显存档位推荐运行路线的速查表，以及在线 4D 选择器与逐条运行数据文件。以 Apache-2.0 许可的数据仓库形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 142 条带来源的运行数据，三维度标签（硬件/量化/引擎）
- 覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/TPU 多硬件
- 按 16GB/24GB/32GB/48GB+/统一内存/服务器档位给出路线表
- 提供在线 4D 选择器与 BENCHMARKS.md 逐条数据

## 适用场景

- 根据手里显卡显存档位挑选合适的量化与推理引擎组合
- 对比 llama.cpp/vLLM/MLX 等引擎在该模型上的实测速度
- 查阅量化方案（GGUF/INT4/NVFP4 QAT）的质量与体积数据

## 场景标签

`模型评测` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L33: > 142 runs (135 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quan
> L37: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 32 --> 43
    line [33, 36, 37, 38, 39, 41, 42]
```

2026-12-20 33 → 2027-01-01 42（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ef60eac99d3d` · [字段定义](../../DATASET.md)*
