# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 38 · HTML · 推送 2026-12-27 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Qwen4-35B-A3B 量化×硬件×引擎的实测基准数据集与速查表**

收录 Qwen4-35B-A3B 模型在量化等级、显存档位与推理引擎三维度下的 176 条实测数据（含 146 条社区/作者一手数据、30 条官方/机构数据），按显存档位分组输出解码速度、量化质量（KLD/Top-1/PPL）速查表与图表，支持明暗主题，附在线 4D 选择器与 data.json 逐条数据。面向在本地或服务器上为该模型选量化方案与引擎的用户；同协议组可直接对比，跨协议组仅作方向性参考。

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

- 176 条实测数据，每条带硬件/量化/引擎三级标签
- 按显存档位（8GB 至服务器多卡）分组的速查表
- 量化质量测量：KLD、Top-1、PPL 漂移
- 提供在线 4D 矩阵选择器与逐条数据 BENCHMARKS

## 适用场景

- 按手中显卡显存选择该模型的量化档位与引擎
- 对比不同量化格式在相近体积下的质量损失
- 查询特定 GPU 型号上各引擎的单流解码速度

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L27: > 176 runs (146 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L29: **Keywords:** Qwen4-35B-A3B benchmark, quantization matrix, speed and quality comparison, GGUF, Unsloth, llama.cpp,
> L31: > Main content: public "quant tier x hardware x engine" quick-reference tables and detail (below and BENCHMARKS.md)

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 33 --> 39
    line [34, 37, 38, 38]
```

2026-12-21 34 → 2026-12-28 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d699b412a415` · [字段定义](../../DATASET.md)*
