# lifeidle/muse-glimmer-1.5-30b-benchmarks

⭐ 38 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/lifeidle/muse-glimmer-1.5-30b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Muse Glimmer 1.5 30B 本地推理的量化×硬件×引擎基准数据集**

收录 Muse Glimmer 1.5 30B 模型在本地设备上的公开基准测试：105 条运行记录（97 条社区一手、7 条官方/机构），每条带硬件/显存、量化方式、推理引擎三层标签，附单流解码速度与质量条件。按 16GB/24GB/32GB/48GB+/Mac 统一内存等显存档位组织选型路线表，并按模型选择、引擎与量化档匹配、速度读取三张图组织。数据来自社区投稿并标注来源 ID，完整逐条数据存于仓内 BENCHMARKS 文件与 data.json。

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

- 105 条带三层标签（硬件/量化/引擎）的逐条运行记录，来源可溯
- 按显存档位（16GB–48GB+、Mac 统一内存、服务器）组织推荐路线表
- 覆盖 NVIDIA/AMD/Apple/Intel Arc/Ascend NPU/TPU 多平台与 llama.cpp/vLLM/MLX 等引擎
- 提供在线 4D 选择器与离线矩阵等交互工具

## 适用场景

- 按手头显存档位查找该模型对应的量化方案与引擎组合
- 对比不同 GPU/NPU 上该模型本地推理的单流解码速度
- 查询某条基准数据的完整配置（上下文/预填/内存）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: > 105 runs (97 community/first-hand, 7 official/institutional); each carries three tags L1 hardware/VRAM x L2 quant
> L25: > Public "quant x hardware x engine" benchmarks for Muse Glimmer 1.5, using the same method as sister repos `lifeid
> L39: **Full detail (all 105 runs · one table grouped by tier · descending representative speed within tier)**

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/muse-glimmer-1.5-30b-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 32 --> 39
    line [33, 36, 37, 38]
```

2026-12-20 33 → 2026-12-26 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2a52a1a4347f` · [字段定义](../../DATASET.md)*
