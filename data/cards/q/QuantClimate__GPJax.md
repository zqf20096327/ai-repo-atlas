# QuantClimate/GPJax

⭐ 680 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/QuantClimate/GPJax) · [官网](https://gpjax.quantclimate.com) · 组织维护

**面向科研人员的 JAX 高斯过程建模库**

基于 JAX 与 Equinox 的高斯过程（GP）模型库，提供低层接口，代码结构贴近 GP 的数学表达，便于研究者按需扩展。附带示例 notebook，覆盖入门（核函数、回归、分类）、加速（稀疏 GP、随机变分推断、状态空间 GP）与应用建模（图核、多输出 GP、空间建模、海洋流建模）等主题，并通过 jupytext 在 .py 与 .ipynb 间转换。安装支持 PyPI 与 conda-forge，开发版可从源码构建；提供 Slack 社区与贡献指南，引用一篇 JOSS 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 JAX 与 Equinox 的低层高斯过程接口，结构贴近数学表达
- 示例覆盖稀疏 GP、自然梯度、状态空间 GP、多输出 GP 等方法
- PyPI / conda-forge 安装，源码开发模式提供测试命令
- 配套 JOSS 论文可引用

## 适用场景

- 用 JAX 构建和扩展自定义高斯过程模型
- 对空间数据或海洋流等场景做 GP 建模
- 学习稀疏变分推断、自然梯度等 GP 加速方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: GPJax aims to provide a low-level interface to Gaussian process (GP) models in
> L17: Jax, structured to give researchers maximum

## 星数曲线

```mermaid
xychart-beta
    title "QuantClimate/GPJax 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 673 --> 681
    line [674, 676, 675, 678, 679, 678, 679, 680, 680]
```

2026-11-19 674 → 2026-12-18 680（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0648c7538f9a` · [字段定义](../../DATASET.md)*
