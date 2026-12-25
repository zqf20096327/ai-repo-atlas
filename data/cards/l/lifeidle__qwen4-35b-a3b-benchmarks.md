# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 34 · HTML · 推送 2026-12-24 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**面向本地部署者的 Qwen4-35B-A3B 量化×硬件×引擎基准矩阵**

围绕 Qwen4-35B-A3B 汇集的量化性能基准数据集：收录 150 条运行记录（含社区与官方/机构来源），每条标注硬件/显存、量化格式、推理引擎三层维度，报告单流解码速度与质量条件；按 ≤12GB 到服务器多 GPU 的显存档位组织速查表，区分单流与聚合口径、标注衍生权重等特殊条件。提供 data.json 方法说明、离线矩阵图与在线 4D 选择器，图表支持中英双语与明暗主题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 条带三层标签（硬件/显存 × 量化 × 引擎）的运行记录
- 按 8GB 到多 GPU 的显存档位给出首选路线速查表
- 在线 4D 选择器与离线矩阵图，中英双语、明暗主题
- 区分单流/聚合口径并标注衍生权重、短提示峰值等条件

## 适用场景

- 按我的显存档位查找合适的量化等级与引擎组合
- 对比 llama.cpp/Strata/vLLM 等引擎在不同 GPU 上的解码速度
- 评估低比特量化后的模型尺寸、得分与保真度
- 为我手头的 GPU 选取本地部署配置参考

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L21: > 150 runs (120 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L23: **Keywords:** Qwen4-35B-A3B benchmark, quantization matrix, speed and quality comparison, GGUF, Unsloth, llama.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-21 34 → 2026-12-25 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e00c741c42c7` · [字段定义](../../DATASET.md)*
