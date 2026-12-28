# thc1006/qwen3.6-speculative-decoding-rtx3090

⭐ 34 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/thc1006/qwen3.6-speculative-decoding-rtx3090) · 个人维护

**RTX 3090 上 Qwen3.6 投机解码的实测数据与审计研究**

针对 llama.cpp 在单张 RTX 3090 上运行 Qwen3.6-35B-A3B GGUF 量化模型的投机解码微基准研究，提供原始数据、分析脚本与可复现流程。仓库分两层：早期 v1-v3 存档运行，以及带匹配基线、GPU 遥测和逐请求记录的受控运行（3002 次臂运行）。审计撤回了原头条机制（100% 接受率归因 MoE 开销），ERRATA.md 记录全部更正，配对块分析与自助法/t 区间脚本拒绝数据漂移。面向需要复现或核验该硬件区间推理性能的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 存档层与受控层两级数据，受控层含匹配无投机基线与 GPU 遥测
- 自查撤回'100% 草稿接受率'头条机制，ERRATA.md 列全部更正项
- 配对块分析脚本提供自助法与 t 区间两种区间估计
- 提供固定二进制、ABBA 排序的受控复测 harness bench/retest_runner.py

## 适用场景

- 复现该模型与硬件组合下的投机解码基准数据
- 在报告 llama.cpp 性能数字前核查本研究的勘误
- 参考其受控实验设计（拉丁方/ABBA/预注册式分析计划）开展推理基准测试

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L11: > one run per cell. It is a single-request decode microbenchmark for exactly the
> L16: > The **controlled tier** is runs A to W2, 3002 arm-runs in 74 directories,

## 星数曲线

```mermaid
xychart-beta
    title "thc1006/qwen3.6-speculative-decoding-rtx3090 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 33 --> 36
    line [35, 34, 34]
```

2026-11-29 35 → 2026-12-28 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7acf9f278a14` · [字段定义](../../DATASET.md)*
