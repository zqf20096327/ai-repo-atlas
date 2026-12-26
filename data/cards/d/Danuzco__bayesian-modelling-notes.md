# Danuzco/bayesian-modelling-notes

⭐ 62 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Danuzco/bayesian-modelling-notes) · [官网](https://doctoradoia.cl/cuerpo-academico/daniel-uzcategui/) · 个人维护

**智利人工智能博士项目的贝叶斯建模课程手写讲义与代码**

为 Doctorado en Inteligencia Artificial（智利）贝叶斯建模课程编写的手写讲义与 Jupyter notebook 仓库，由授课教师维护，课程进行中、随授课进度增补。内容从集合论、概率论、随机变量起步，覆盖共轭模型、Kalman 滤波、高斯过程、MCMC（含 Hamiltonian Monte Carlo）、变分推断、层次模型与概率图模型。notebook 先用 jax.grad/jit/vmap 从零实现 HMC 与 VI，再过渡到 PyMC；讲义提供 PDF 与 LaTeX 源码，notebook 附带输出可直接在 GitHub 查看，部分页面混有西班牙语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 讲手写讲义 PDF + LaTeX 源码，随课程更新
- HMC 与变分推断用 JAX 从零实现（jax.grad/jit/vmap）
- 9 个 Jupyter notebook，保存输出可在 GitHub 直接查看
- conda 或 pip 两种本地运行方式

## 适用场景

- 系统学习贝叶斯统计到概率机器学习的课程讲义
- 通过从零实现理解 HMC 与变分推断的原理
- 在 PyMC 与 JAX 中练习概率推断编程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **Lecture notes and code for the *Bayesian Modelling* course of the
> L9: Lectures
> L17: Four handwritten pages: a Gaussian prior derivation, the Kalman filter update, the Gaussian-process posterior and t

## 星数曲线

```mermaid
xychart-beta
    title "Danuzco/bayesian-modelling-notes 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-26"]
    y-axis "stars" 55 --> 63
    line [56, 57, 58, 59, 60, 61, 62, 62]
```

2026-11-27 56 → 2026-12-26 62（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8b72a79574ac` · [字段定义](../../DATASET.md)*
