# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 38 · HTML · 推送 2026-12-26 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Qwen4-35B-A3B 量化×硬件×引擎的一手实测数据集**

收录 164 条（134 条社区/作者一手、30 条官方/机构）针对 Qwen4-35B-A3B 的推理基准数据，每条按硬件/显存档位、量化方案、推理引擎三层标签组织，覆盖 llama.cpp、Strata、Basalt、vLLM、SGLang 等 9 类引擎与 15 个量化家族。提供量化后估分图、显存档位查找表、单流解码速度矩阵，图表支持明暗主题与中英双语，附 data.json 方法说明与在线 4D 选择器。数据以表格与图表形式发布，Apache-2.0 许可。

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

- 164 条带三层标签（硬件×量化×引擎）的实测数据
- 按 8GB–服务器/多 GPU 显存档位组织的速查表
- 单流解码与聚合吞吐分开标注，不混计
- 在线 4D 选择器与 data.json 方法说明

## 适用场景

- 选显卡前查我的显存档位该跑哪个量化方案
- 对比 llama.cpp、Strata、vLLM 在同一张卡上的解码速度
- 查某条社区实测的完整配置与测试条件

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L21: > 164 runs (134 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L23: **Keywords:** Qwen4-35B-A3B benchmark, quantization matrix, speed and quality comparison, GGUF, Unsloth, llama.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 33 --> 39
    line [34, 37, 38]
```

2026-12-21 34 → 2026-12-27 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `11cab5f3f22f` · [字段定义](../../DATASET.md)*
