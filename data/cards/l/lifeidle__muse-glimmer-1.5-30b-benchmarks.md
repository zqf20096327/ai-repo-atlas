# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 33 · HTML · 推送 2026-12-20 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理的跨硬件量化基准数据集**

面向本地部署者收集的开源基准矩阵：围绕 Meta 的 Muse Glimmer 1.5 30B 模型，汇总 75 条运行记录（68 条社区一手、7 条官方/机构），每条按硬件/显存、量化格式、推理引擎三维打标，覆盖 NVIDIA、Apple、AMD、Intel Arc、Ascend NPU、Google TPU 等平台与 llama.cpp、vLLM、MLX 等引擎。README 以分层路线表（16GB/24GB/32GB/48GB+ 等）组织数据，每行标注来源与 #id，完整逐条数据另存于 BENCHMARKS.md 与 data.json，并提供在线 4D 选择器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 75 条逐条溯源的运行数据，每条带硬件×量化×引擎三维标签
- 覆盖 NVIDIA/Apple/AMD/Intel Arc/Ascend NPU/TPU 多平台
- 按显存层级给出推荐路线表（16GB 到 48GB+ 与 Mac 统一内存）
- 提供在线 4D 矩阵选择器与 per-run 数据文件

## 适用场景

- 根据我的显存大小查找该模型可用的量化与引擎组合
- 对比不同本地推理引擎在相同硬件上的解码速度
- 查阅某条具体运行配置的上下文长度与内存条件

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L21: > 75 runs (68 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quanti
> L25: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-20 33 → 2026-12-21 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a5b17c0d689b` · [字段定义](../../DATASET.md)*
