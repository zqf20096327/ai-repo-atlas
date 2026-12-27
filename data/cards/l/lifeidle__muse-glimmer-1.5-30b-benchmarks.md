# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 39 · HTML · 推送 2026-12-26 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理基准集：按硬件x量化x引擎选型**

收录 Muse Glimmer 1.5 30B 模型的本地推理基准矩阵，共 116 条数据（108 条社区/一手、7 条官方/机构），每条带硬件/显存、量化、引擎三层标签，覆盖 GGUF、INT4/NVFP4 QAT、DFlash-2 等量化方案与 llama.cpp、vLLM、MLX 等引擎；按 16GB/24GB/32GB/48GB+/Mac 统一内存/服务器分档给出推荐路线，另有逐条数据文件、data.json 方法说明与在线 4D 选择器。与两个姊妹仓库使用相同方法，仅主题模型不同。面向需要按显存与硬件选型本地部署该模型的用户。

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

- 116 条逐条基准数据，三层标签（硬件/量化/引擎）组织
- 按 VRAM 分档的选型路线表（16GB 至 48GB+ 与 Mac/服务器）
- 覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/TPU 多平台
- 在线 4D 选择器与 data.json 估计方法说明

## 适用场景

- 按我的显存档位挑量化方案与推理引擎
- 查具体显卡上该模型的单流解码速度
- 了解 1M 上下文运行所需的显存与卸载配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: > 116 runs (108 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quan
> L25: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid
> L3: License: Apache-2.0 Stars Last commit 116 data rows 33 engines 9 charts 12 quant families

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 32 --> 40
    line [33, 36, 37, 38, 39]
```

2026-12-20 33 → 2026-12-27 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3f11e4954d65` · [字段定义](../../DATASET.md)*
