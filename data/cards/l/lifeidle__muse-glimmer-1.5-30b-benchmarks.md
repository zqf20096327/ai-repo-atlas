# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 42 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理基准数据集，覆盖多平台硬件**

针对 Meta Muse Glimmer 1.5 30B 模型的本地推理基准仓库：汇总 179 条运行记录（含 172 条社区/作者第一手数据），按硬件×量化×推理引擎三个维度组织，覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/Google TPU 等平台，记录 llama.cpp、vLLM、MLX 等引擎的解码速度、GGUF 保真度（KLD/Top-1/PPL）与显存占用。提供 16GB/24GB/32GB/48GB+ 分档选型路线表，并给出在线 4D 选择器与逐条运行数据文件。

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

- 179 条基准运行记录，每条含硬件/量化/引擎三个标签
- 覆盖 NVIDIA、AMD、Apple、Intel Arc、Ascend NPU、Google TPU 等平台
- 提供 16GB 到 48GB+ 显存分档的选型路线表
- 含在线 4D 选择器与逐条运行数据（BENCHMARKS.md、data.json）

## 适用场景

- 按显存档位查找该模型在本机硬件上的推理速度参考
- 对比不同量化方案（GGUF/NVFP4/INT4 等）的质量与体积
- 查询 llama.cpp/vLLM/MLX 等引擎在该模型上的实测表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L33: > 179 runs (172 community/author first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x 
> L37: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 43
    line [33, 36, 37, 38, 39, 41, 42, 42]
```

2026-12-20 33 → 2027-01-02 42（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `489fa7f088c7` · [字段定义](../../DATASET.md)*
