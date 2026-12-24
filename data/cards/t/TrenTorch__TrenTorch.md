# TrenTorch/TrenTorch

⭐ 1,035 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/TrenTorch/TrenTorch) · [官网](https://trentorch.com) · 组织维护

**浏览器内运行的 ML 编程题库：从零用 NumPy 理解框架原理**

收录 2202 道机器学习编程题，覆盖 12 个主题（数学统计、经典 ML、深度学习、Transformer/LLM、推理、视觉、分布式、RL 对齐、生产 ML 等），全程基于原生 NumPy 实现，不含 import torch。在线版通过 Pyodide（WebAssembly）在浏览器中运行并即时判题，进度存入账号；题目含题面、理论、起始文件、测试与参考解答。本地运行需 Node.js 22，登录依赖 Supabase 自备项目密钥。面向已使用 PyTorch 想了解底层机制的人和准备 ML 面试者，无需 GPU。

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

- 2202 道题、12 主题区，全部用原生 NumPy 实现框架机制
- Pyodide（Python→WebAssembly）浏览器内运行与即时判题，无需服务器执行
- 每题含题面、理论讲解、起始文件、测试与参考解答，每日一题
- 在线版源码（SvelteKit）随仓库开放，可本地部署

## 适用场景

- 为 ML 面试准备刷实现题而非只看笔记
- 理解 PyTorch 的 autograd、注意力、KV cache 等底层实现
- 教学场景中在浏览器直接布置和判题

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `13f3cfed1d43` · [字段定义](../../DATASET.md)*
