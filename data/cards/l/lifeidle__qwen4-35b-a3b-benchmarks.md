# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 34 · HTML · 推送 2026-12-21 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**面向本地部署者的 Qwen4-35B-A3B 量化×硬件×引擎基准数据集**

以数据与图表形式组织的基准资料集：收录 114 条运行记录（含 84 条社区/作者一手数据），每条按硬件/显存层级×量化方案×推理引擎三维打标，按 8GB 到服务器多卡等显存档位给出推荐路径与单流解码速度。提供双语文档与在线 4D 选择器，数据存于 data.json 与 BENCHMARKS.md，标注衍生权重、短提示峰值等口径并注明不与单流数据混排。仓库本体不提供可运行的模型或引擎，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 114 条带三维标签的运行记录，84 条为社区/作者一手测试
- 按显存档位（8GB 至服务器多卡）给出首选引擎与量化路线
- 双语图表与在线 4D 量化选择器
- 衍生权重、短提示峰值等口径单独标注，不与单流数据混排

## 适用场景

- 按我的显卡显存档位查该模型该选哪个量化档和引擎
- 比较 llama.cpp / vLLM / SGLang 等引擎在不同硬件上的解码速度
- 评估极限量化（2-bit 等）的体积与质量取舍

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L21: > 114 runs (84 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x 
> L25: > Main content: public "quant tier x hardware x engine" quick-reference tables and detail (below and BENCHMARKS.md)

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-21 34 → 2026-12-22 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `08a6ac90dd33` · [字段定义](../../DATASET.md)*
