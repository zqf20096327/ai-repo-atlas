# Danuzco/bayesian-modelling-notes

⭐ 61 · Jupyter Notebook · MIT · 推送 2026-11-22 · [GitHub](https://github.com/Danuzco/bayesian-modelling-notes) · [官网](https://doctoradoia.cl/cuerpo-academico/daniel-uzcategui/) · 个人维护

**智利人工智能博士项目贝叶斯建模课程的手写讲义与 Jupyter notebook**

由物理博士 Daniel Uzcategui 在智利 Doctorado en Inteligencia Artificial 项目授课期间编写的手写讲义（iPad 手写 PDF，部分附 LaTeX 排版版）与配套 Jupyter notebook。课程共 10 讲，从集合论、概率论、随机变量等基础讲到共轭模型、Kalman 滤波、高斯过程、MCMC、变分推断和层次模型；notebook 用 JAX 从零实现 HMC 与变分推断（依赖 jax.grad/jit/vmap），再经 PyMC 重复同样思路。notebook 保存了运行输出，可直接在 GitHub 查看；课程仍在进行中，部分页面混有西班牙语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 讲课程地图：从集合论/概率基础到高斯过程、MCMC、变分推断与层次模型
- HMC 与变分推断用 JAX 从零实现（jax.grad、jit、vmap），不依赖概率编程库
- 同一思想在 PyMC 中再现（NUTS、非中心化八校模型、ADVI 对比）
- notebook 已存输出结果，无需运行即可在 GitHub 查看图表

## 适用场景

- 学习贝叶斯建模课程从基础到层次模型的完整脉络
- 通过 JAX 从零实现理解 HMC 和变分推断的机制
- 参考 PyMC 中 Kalman 滤波、GP 回归、八校模型等示例 notebook

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **Lecture notes and code for the *Bayesian Modelling* course of the
> L29: The notebooks also work as an **introduction to probabilistic inference in JAX**:
> L35: The course goes from the foundations (sets, probability, random variables) to

## 星数曲线

```mermaid
xychart-beta
    title "Danuzco/bayesian-modelling-notes 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 37 --> 63
    line [39, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-15 39 → 2026-12-11 61（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c950ace29442` · [字段定义](../../DATASET.md)*
