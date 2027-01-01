# cadamcat/llms-on-apple-neural-engine

⭐ 10 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cadamcat/llms-on-apple-neural-engine) · 个人维护 · 中文 README

**在 Apple Silicon 上对比 NPU 与 GPU 运行本地 LLM 的基准研究**

围绕“Mac 上的语言模型该跑在神经网络引擎（ANE）还是 GPU”这一问题的基准研究仓库：用 Core ML、Core AI、MLX 与 Metal 测量 Qwen3-4B 等模型的 prefill 速度、生成吞吐、延迟、内存与能耗，覆盖 INT4/INT8、W4A16/A8W4 量化与 FP16 算术；提供 uv 安装的 ane-scope 命令行工具以复现实验，results/ 目录存放原始数据，findings/ 存放结论与局限。声明为研究而非受支持产品，数据仅来自一台 M5 Pro，并设有更正记录页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ANE 与 GPU 在六种 prompt 长度下的速度与能耗对比数据
- ane-scope CLI 提供 compatibility 等可复现测试套件
- results/ 目录公开实验原始数据，无 Apple 硬件也可用 NumPy 核验
- findings/ 与 workarounds/ 记录结论、局限与可行方案

## 适用场景

- 决定本地 LLM 在 Mac 上部署到 ANE 还是 GPU 前查阅实测数据
- 将自己的 transformer 模型导出到 ANE 前做布局与量化测试
- 复现或核验已发表的基准数字

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L18: **Start here:** Full results · What to expect · Exporting your own model · What works · All findings · Reproduce · 
> L55: - 🧪 **Checking or refuting any of this:** how to reproduce it.
> L57: This is research, not a supported product. Everything comes from one Mac, nobody else has reproduced it yet, and th

## 星数曲线

```mermaid
xychart-beta
    title "cadamcat/llms-on-apple-neural-engine 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-26 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `67299b77c1d0` · [字段定义](../../DATASET.md)*
