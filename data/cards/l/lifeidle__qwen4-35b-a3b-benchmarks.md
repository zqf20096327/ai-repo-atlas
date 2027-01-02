# lifeidle/qwen4-35b-a3b-benchmarks

⭐ 41 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) · [官网](https://models.specul.com/benchmark/matrix4d.html) · 个人维护 · 中文 README

**Qwen4-35B-A3B 量化×硬件×引擎本地推理基准数据集**

收录 259 条（其中 229 条为社区/作者一手实测）Qwen4-35B-A3B 量化运行数据，按 VRAM 档位、量化层级、推理引擎三个维度打标，覆盖 llama.cpp、Strata、vLLM、SGLang 等引擎与 RTX 30/40/50 系、Apple Silicon、MI355X、B200、PS5 Linux 等硬件。提供量化后估算分数、速度速查表、KLD/Top-1/PPL 保真度对比与在线 4D 选择器；双语图表，跨协议组标注为仅方向性参考。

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

- 259 条运行数据，每条带硬件×量化×引擎三重标签，单流与聚合口径不混用
- 同尺寸量化质量对比：KLD、Top-1、PPL 漂移指标
- 按 VRAM 档位（8GB 至多卡服务器）的首选路线速查表
- 在线 4D 交互选择器与双语图表

## 适用场景

- 选显卡前查对应 VRAM 档位的实测解码速度
- 对比不同量化格式在相近体积下的质量损失
- 为本地部署挑选引擎与量化档位组合

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Benchmark Matrix: Quantization × Hardware × Engine
> L27: > 259 runs (229 community/author first-hand, 30 official/institutional); each carries three tags L1 hardware/VRAM x
> L29: **Keywords:** Qwen4-35B-A3B benchmark, quantization matrix, speed and quality comparison, GGUF, Unsloth, llama.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-benchmarks 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 42
    line [34, 37, 38, 39, 40, 41, 41]
```

2026-12-21 34 → 2027-01-02 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `735d5cf17649` · [字段定义](../../DATASET.md)*
