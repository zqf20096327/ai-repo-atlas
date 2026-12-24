# TrenTorch/TrenTorch

⭐ 1,035 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/TrenTorch/TrenTorch) · [官网](https://trentorch.com) · 组织维护

**浏览器内运行 2202 道 ML 编程题，从 NumPy 原理学机器学习**

一个机器学习教育平台与题库仓库：2202 道编程题分布在 12 个主题区（数学统计、经典 ML、深度学习、Transformer/LLM、推理、视觉、分布式、生产 ML 等），全部基于原始 NumPy 实现，课程中不使用 import torch。题目在浏览器中通过 Pyodide（WebAssembly 的 Python）运行并即时判分，进度保存到账号；本地运行需 Node.js 22 并 npm install 启动 SvelteKit 应用。面向已使用 PyTorch 想了解底层机制的人和准备 ML 面试的人，无需 GPU。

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

- 2202 道题覆盖 12 个主题区，全程基于原始 NumPy，不使用 PyTorch
- Pyodide（WebAssembly Python）在浏览器内运行判分，无需服务器
- 每题含题面、理论节、起始文件、测试与参考解答，另有每日一题
- 提供本地 SvelteKit 应用源码，可用 npm 运行

## 适用场景

- 为 ML 面试刷题练手而非重读笔记
- 想知道 loss.backward() 等框架操作底层实现的学习者
- 本地部署自托管一套 ML 题库练习环境

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  2202 machine learning coding problems that run in your browser, built on raw NumPy.
> L21: Most people learn ML frameworks by importing them. TrenTorch goes the other way: every operation traces back to raw
> L25: TrenTorch runs at trentorch.com: 2202 coding problems across 12 topic areas, with Python running in your browser th

## 星数曲线

```mermaid
xychart-beta
    title "TrenTorch/TrenTorch 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 859 --> 1051
    line [875, 877, 882, 884, 885, 886, 903, 921, 933, 935, 940, 950, 952, 969, 973, 979, 984, 994, 1009, 1020, 1021, 1024, 1029, 1030, 1035]
```

2026-11-25 875 → 2026-12-24 1,035（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `df190026fef9` · [字段定义](../../DATASET.md)*
