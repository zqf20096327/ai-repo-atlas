# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 39 · HTML · 推送 2026-12-27 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Meta 30B 本地模型 Muse Glimmer 1.5 的跨硬件推理基准数据集**

收录 Muse Glimmer 1.5 30B 模型在 NVIDIA / AMD / Apple / Intel Arc / Ascend NPU / Google TPU 等硬件上的 124 条运行记录（含社区一手与官方数据），每条按硬件/VRAM、量化、引擎三层标注，覆盖 llama.cpp、vLLM、MLX 及多个自研引擎与 DFlash-2、INT4/NVFP4 QAT 等量化方案；提供按显存档位（16GB/24GB/32GB/48GB+/统一内存）选路线的表格、量化保真度指标（KLD/Top-1/PPL）与在线 4D 矩阵选择器。面向需要挑选本地推理引擎与量化档位的用户；数据含衍生权重与核 A/B 测项的警示标记，跨协议组仅作方向性参考。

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

- 124 条带三层标注（硬件 x 量化 x 引擎）的实测记录，逐条给出数据来源
- 按显存档位组织的首选路线表，覆盖 16GB 到 48GB+ 及 Mac 统一内存
- 量化保真度横向对比（KLD/Top-1/PPL）与五个量化包评分对比
- 在线 4D 矩阵选择器与逐条运行的离线数据文件（BENCHMARKS.md/data.json）

## 适用场景

- 为我的 16GB/24GB 显卡挑选该模型合适的量化档位与推理引擎
- 对比 llama.cpp、vLLM、MLX 等引擎在该 30B 模型上的解码速度
- 评估不同量化方案相对全量分数的保真度损失

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L33: > 124 runs (116 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quan
> L37: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 32 --> 40
    line [33, 36, 37, 38, 39, 39]
```

2026-12-20 33 → 2026-12-28 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1aa6f77b9e9d` · [字段定义](../../DATASET.md)*
