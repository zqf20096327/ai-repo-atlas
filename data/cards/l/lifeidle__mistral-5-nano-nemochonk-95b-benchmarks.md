# lifeidle/mistral-5-nano-nemochonk-95b-benchmarks

⭐ 15 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/lifeidle/mistral-5-nano-nemochonk-95b-benchmarks) · [官网](https://lifeidle.github.io/mistral-5-nano-nemochonk-95b-benchmarks/) · 个人维护 · 中文 README

**Mistral 5 Nano 量化×硬件×引擎本地推理实测数据集**

收集整理 Mistral 5 Nano（NemoChonk-Nano-95B-A7B，95B 总参/6.7B 激活 MoE）的公开本地推理实测数据，共 29 条，按硬件/显存、量化版本、推理引擎三个维度组织，覆盖 llama.cpp、chonk.cpp、oMLX、Magnitude 等引擎与 GGUF/MLX 等格式，提供在线四维选型页面及离线 decision.html、matrix3d.html 交互图表，数据中英双语展示。面向需要在自有硬件上选择量化档位与推理路线的本地部署者；数据来自社区实测（含 SHA256 回执）与官方/机构来源，衍生重打包权重单独标注，估分数值被声明为方向性估算而非实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 条公开实测按硬件×量化×引擎三维交叉编目
- 统一基线图：GGUF 体积×量化后推测跑分（满血跑分×逐档保真度）
- 提供在线 4D 选型矩阵与离线 decision.html / matrix3d.html 交互图表
- 收录社区实测（SHA256 回执）并开放 Issue/PR 提交新实测

## 适用场景

- 为我的 24GB 显卡挑选合适的量化档位与引擎参数
- 在 Mac 统一内存设备上比较 oMLX 与 llama.cpp 的解码速度
- 查阅各量化档位的保真度（Top-1/KLD）数据做选型决策

## 场景标签

 · 领域:LLM 本地推理基准/选型数据

## 证据(README 行号)

> L23: > 本仓记录 Mistral 5 Nano 的「量化 × 硬件 × 引擎」公开实测，方法与姊妹仓 `lifeidle/qwen4-35b-a3b-benchmarks` 一致，仅主模型不同。完整逐条数据见 BENCHMARKS.m
> L126: > 本仓库收集公开来源的实测：量化档位、硬件、引擎三维交叉下的速度与质量。完整数据与来源见 BENCHMARKS.md。
> L27: > 每条实测同时打三个标签：**L1 硬件/显存**（装得下什么、带宽多少）、**L2 量化版本**（质量损失与体积）、**L3 引擎驱动**（llama.cpp / chonk.cpp / oMLX / Magnitude + 

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/mistral-5-nano-nemochonk-95b-benchmarks 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-20 14 → 2026-12-26 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bf66f010cc05` · [字段定义](../../DATASET.md)*
