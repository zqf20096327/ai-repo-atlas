# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 34 · HTML · 推送 2026-12-24 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Qwen4-35B-A3B 量化×硬件×引擎本地推理速度基准数据集**

汇总 130 条 Qwen4-35B-A3B 本地运行记录（100 条社区/作者一手、30 条官方/机构），每条带硬件/量化/引擎三层标签，按显存档位（8GB 至服务器多卡）给出快速选型表与解码速度明细；数据含衍生权重与短提示峰值标记，附 data.json 方法说明、双语图表、离线矩阵与在线 4D 选择器。仓库本身为基准数据与图表，不含可安装运行的程序。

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

- 130 条带三层标签（硬件×量化×引擎）的实测记录
- 按显存档位组织的选型表（≤12GB 至多卡服务器）
- 双语图表支持明暗主题，附在线 4D 选择器与 per-run 数据

## 适用场景

- 选显卡前查我的 VRAM 档位该用哪个引擎和量化
- 对比 llama.cpp/vLLM 等引擎在本型号模型上的解码速度
- 评估 2-bit 量化后的体积与质量取舍

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L21: > 130 runs (100 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L25: > Main content: public "quant tier x hardware x engine" quick-reference tables and detail (below and BENCHMARKS.md)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ef6a4630d535` · [字段定义](../../DATASET.md)*
