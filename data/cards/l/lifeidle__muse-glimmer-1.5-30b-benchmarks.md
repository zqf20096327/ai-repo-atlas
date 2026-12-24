# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 37 · HTML · 推送 2026-12-24 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理的量化×硬件×引擎基准数据集**

以公开数据集形式收录 Muse Glimmer 1.5 30B（Meta 30B 本地模型）的本地推理基准：95 条运行记录（含 87 条社区/第一手、7 条官方/机构），每条带硬件/量化/引擎三层标签，按显存档位（16GB/24GB/32GB/48GB+/统一内存/服务器）分组组织，覆盖 NVIDIA、AMD、Apple、Intel Arc、Ascend NPU、Google TPU 与 PS5 等平台。提供三张图读取流程、在线 4D 选择器与逐条数据文件 BENCHMARKS.md；同一方法也用于姊妹仓库的其他模型。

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

- 95 条带三层标签（硬件×量化×引擎）的运行记录，来源逐条可溯
- 按显存档位组织的选型路径表与硬件查询映射
- 在线 4D 矩阵与量化选择器交互页面
- 与 qwen4、mistral 姊妹仓库共用同一基准方法

## 适用场景

- 根据我的显存档位选择该模型的量化方案与推理引擎
- 比较 RTX 4090、M5 Max、RX 7900 XTX 等设备上的解码速度
- 查阅 DFlash-2、INT4/NVFP4 QAT 等量化与投机解码的实测数据

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Muse Glimmer 1.5 30B Benchmark Matrix: Quantization x Hardware x Engine
> L21: > 95 runs (87 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quanti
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `baaf8ab27526` · [字段定义](../../DATASET.md)*
