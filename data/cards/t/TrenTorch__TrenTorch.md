# TrenTorch/TrenTorch

⭐ 1,038 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/TrenTorch/TrenTorch) · [官网](https://trentorch.com) · 组织维护

**浏览器内运行 2220 题、用 NumPy 从零理解机器学习原理的练习平台**

TrenTorch 提供 2220 个机器学习编码题，覆盖数学统计、经典 ML、深度学习、Transformer/LLM、推理（KV cache、量化）、视觉、分布式、RL 与生产 ML 等 12 个领域；所有实现基于原始 NumPy，课程中不出现 import torch。题目运行在浏览器内的 Pyodide（WebAssembly Python），即时判分，进度存到账号。可在线使用 trentorch.com，也可用 Node.js 22 本地运行 SvelteKit 网页应用。面向已使用 PyTorch 想了解底层机制的人和准备 ML 面试的人，无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2220 道编码题、12 个主题领域，全部基于原始 NumPy 实现
- Python 在浏览器内经 Pyodide（WebAssembly）运行并即时判分，无需服务器
- 每题含题面、理论讲解、起始文件、测试与参考解答
- 可本地运行网页应用，题目以纯文件形式存储便于增改

## 适用场景

- 从零实现 loss.backward() 等操作来理解 PyTorch 底层机制
- ML 面试准备时刷真实的实现型题目
- 在浏览器中直接练习，无需安装 GPU 或 Python 环境

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L21: Most people learn ML frameworks by importing them. TrenTorch goes the other way: every operation traces back to raw
> L25: TrenTorch runs at trentorch.com: 2220 coding problems across 12 topic areas, with Python running in your browser th
> L356:  Do I need a GPU, PyTorch, or TensorFlow?

## 星数曲线

```mermaid
xychart-beta
    title "TrenTorch/TrenTorch 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 861 --> 1054
    line [877, 882, 884, 885, 886, 903, 921, 933, 935, 940, 950, 952, 969, 973, 979, 984, 994, 1009, 1020, 1021, 1024, 1029, 1030, 1035, 1038]
```

2026-11-26 877 → 2026-12-25 1,038（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d8d344f08332` · [字段定义](../../DATASET.md)*
