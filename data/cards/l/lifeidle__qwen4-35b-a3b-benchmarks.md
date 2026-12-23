# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 34 · HTML · 推送 2026-12-22 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Qwen4-35B-A3B 量化×硬件×引擎本地推理基准数据集**

汇总 123 条 Qwen4-35B-A3B 本地解码速度与量化质量的第一手/官方运行记录（93 条社区/作者实测，30 条官方/机构数据），每条按硬件/显存、量化档位、推理引擎三维标注，并按 ≤12GB 到服务器多卡等显存档位分组给出快速查表。提供 GGUF 体积×质量估算图、在线 4D 选择器与 per-run 数据文件（BENCHMARKS/data.json），双语图表支持明暗主题。纯数据/文档仓库，不包含可安装软件本体。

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

- 123 条运行记录，按硬件×量化×引擎三标签组织
- 按 VRAM 档位（≤12GB 至多卡服务器）分组的快速查表
- 在线 4D 量化选择器与逐条运行数据（data.json）
- 覆盖 llama.cpp、vLLM、SGLang 等多引擎与 GGUF/NVFP4 等量化格式

## 适用场景

- 为我的显卡选合适的量化档位与推理引擎
- 对比不同引擎在同一硬件上的解码速度
- 估算某量化版本本地占用与质量损失

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L21: > 123 runs (93 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x 
> L25: > Main content: public "quant tier x hardware x engine" quick-reference tables and detail (below and BENCHMARKS.md)

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-21 34 → 2026-12-23 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3cd31d628c14` · [字段定义](../../DATASET.md)*
