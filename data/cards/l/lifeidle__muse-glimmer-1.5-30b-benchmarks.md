# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 37 · HTML · 推送 2026-12-23 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理基准数据集：量化×硬件×引擎**

收录 88 条（含 80 条社区/一手）本地推理基准数据，每条带硬件/VRAM、量化、引擎三类标签，覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/Google TPU/Tenstorrent 等平台与 llama.cpp、vLLM、MLX 等引擎。按 VRAM 档位（16GB/24GB/32GB/48GB+ 等）组织选型路线表，提供量化后估分、硬件查找图与在线 4D 选择器；每条数据注明来源与 SHA-256 一致性等条件，完整逐条数据在 BENCHMARKS.md。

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

- 88 条基准数据，每条带硬件×量化×引擎三元标签与来源
- 按 VRAM 档位组织的选型路线表（16GB 至 48GB+、Mac 统一内存、服务器）
- 覆盖 16 种引擎、12 个量化家族，含 GGUF 保真度与 NVFP4 QAT 数据
- 提供在线 4D 交互选择器与逐条数据文件 BENCHMARKS.md

## 适用场景

- 按自己的显卡 VRAM 档位查找该模型可用的量化与引擎组合
- 对比不同硬件平台上该模型的单流解码速度
- 查阅量化版本相对满血分数的方向性估计与保真度数据

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L21: > 88 runs (80 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quanti
> L25: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32 --> 38
    line [33, 36, 37, 37]
```

2026-12-20 33 → 2026-12-24 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `522434b65686` · [字段定义](../../DATASET.md)*
