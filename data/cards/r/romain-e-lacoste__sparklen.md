# romain-e-lacoste/sparklen

⭐ 21 · Python · BSD-3-Clause · 推送 2026-11-08 · [GitHub](https://github.com/romain-e-lacoste/sparklen) · [官网](https://arxiv.org/pdf/2502.18979) · 个人维护

**为 Python 用户提供高维指数 Hawkes 过程统计学习工具集**

Sparklen 是面向指数 Hawkes 过程的 Python 统计学习工具包，聚焦高维场景。提供基于聚类的仿真方法生成事件，支持多变量 Hawkes 过程推断的通用框架，并在监督学习框架下处理多类分类问题。计算密集部分由 C++ 核心承担，通过 SWIG 生成的包装代码接入 Python；可用 pip 安装，或从源码构建（需 C++ 编译器）。附 arXiv 论文引用信息，由 Veolia-École polytechnique 数学建模与生物多样性讲席支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于聚类的仿真方法生成 Hawkes 事件
- 多变量 Hawkes 过程推断的通用框架
- 高维设置下的多类分类新方法
- C++ 核心 + SWIG 包装实现计算部分

## 适用场景

- 生成多变量 Hawkes 过程的事件数据用于研究
- 对高维 Hawkes 过程做参数推断与估计
- 在监督学习框架下做多类分类实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: The purpose of the `Sparklen` package is to provide the `Python` community with
> L16: the study of exponential Hawkes processes, with a particular focus
> L24:  * Novel approaches to address the challenge of multiclass

## 星数曲线

```mermaid
xychart-beta
    title "romain-e-lacoste/sparklen 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-16", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [22, 21, 21]
```

2026-11-21 22 → 2026-12-20 21（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e12a4af6fca4` · [字段定义](../../DATASET.md)*
