# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 37 · HTML · 推送 2026-12-22 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理基准数据集：83 组量化×硬件×引擎实测**

以数据集形式收录 Muse Glimmer 1.5 30B（Meta 30B 模型）的本地推理基准：83 组运行数据（75 组社区/第一手、7 组官方/机构），每条带硬件/VRAM、量化、引擎三层标签，覆盖 NVIDIA/Apple/AMD/Intel Arc/Ascend NPU/TPU 等。提供三张图与按显存档位（16GB/24GB/32GB/48GB+/统一内存/服务器）的路由表，含 GGUF 保真度、DFlash-2 投机解码、INT4/NVFP4 QAT、llama.cpp/vLLM/MLX 速度对比；逐条数据在 BENCHMARKS.md 与 data.json 中给出来源与方法。配套在线 4D 选择器。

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

- 83 组带三层标签（硬件×量化×引擎）的运行数据，逐条标注来源
- 按 VRAM 档位整理的推荐路由表（16GB 至 48GB+/服务器）
- 覆盖 NVIDIA、Apple Silicon、AMD、Intel Arc、Ascend NPU、TPU、Tenstorrent 等平台
- 聚合吞吐与单流速度分开统计，不混合计入

## 适用场景

- 选购显卡前查询该模型在目标硬件上的实测速度
- 按显存档位选择合适的量化等级与推理引擎
- 查阅量化（GGUF/INT4/NVFP4）对质量与速度影响的逐条数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L21: > 83 runs (75 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quanti
> L25: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 32 --> 38
    line [33, 36, 37]
```

2026-12-20 33 → 2026-12-23 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `212146b978dc` · [字段定义](../../DATASET.md)*
