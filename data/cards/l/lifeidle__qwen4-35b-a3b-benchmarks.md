# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 41 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**本地用户查询 Qwen4-35B-A3B 在不同量化/硬件/引擎下的实测数据集**

以基准数据集与图表形式组织的仓库：汇总 200 条运行记录（170 条社区/作者一手数据、30 条官方/机构数据），对 Qwen4-35B-A3B 按 VRAM 档位、量化方案、推理引擎（llama.cpp/Strata/Basalt/vLLM/SGLang 等 9 个引擎家族）三个维度交叉编目，输出解码速度、量化质量（KLD/Top-1/PPL）对照表，支持明暗主题，另提供在线 4D 选择器与 data.json 原始数据。自身不含可运行代码，主要为查表式参考内容。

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

- 200 条带三重标签（硬件/量化/引擎）的运行记录，含 15 个量化家族
- 按 ≤12GB 到服务器多卡等 VRAM 档位组织的速查表
- 量化质量实测指标：KLD、Top-1、PPL 漂移
- 中英双语图表与在线 4D 选择器

## 适用场景

- 我买某张卡之前想知道跑这个模型能到多少 tok/s
- 我想对比不同量化格式在同等体积下的质量损失
- 我按显存档位挑选引擎和量化组合

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L27: > 200 runs (170 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L29: **Keywords:** Qwen4-35B-A3B benchmark, quantization matrix, speed and quality comparison, GGUF, Unsloth, llama.cpp,
> L31: > Main content: public "quant tier x hardware x engine" quick-reference tables and detail (below and BENCHMARKS.md)

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33 --> 42
    line [34, 37, 38, 39, 40, 41]
```

2026-12-21 34 → 2027-01-01 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `19c8c1194339` · [字段定义](../../DATASET.md)*
