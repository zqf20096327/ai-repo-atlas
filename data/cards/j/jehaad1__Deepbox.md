# jehaad1/Deepbox

⭐ 23 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jehaad1/Deepbox) · [官网](https://deepbox.dev) · 个人维护

**TypeScript 的 AI 与数值计算工具库：张量/ML/NN/统计/绘图**

零运行时依赖的 TypeScript 库，覆盖张量与自动微分、线性代数、DataFrame、统计、经典 ML、神经网络、优化器、数据集与绘图 14 个模块，API 对齐 NumPy/pandas/scikit-learn/PyTorch。提供 CPU、WebGPU（WGSL 计算内核，支持子集算子）与 WASM 三种后端，ESM/CommonJS 双构建并带类型声明，Node.js ≥22.12.0。附带面向编码 agent 的 SKILL.md 使用指南。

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

- 张量/自动微分/神经网络训练，API 对齐 PyTorch 与 scikit-learn
- CPU/WebGPU/WASM 三后端注册机制，WebGPU 走 WGSL 计算内核
- 14 个子路径模块：linalg、stats、dataframe、nn、optim、plot 等
- 安装于 node_modules 的 SKILL.md 供 AI 编码 agent 阅读

## 适用场景

- 在 Node/TypeScript 项目中训练小型神经网络
- 用 JS 做表格数据分析与统计检验
- 浏览器或 Node 中通过 WebGPU 加速张量运算

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Deepbox is a TypeScript library for tensors, linear algebra, tabular data, machine learning, neural networks, stati
> L93: ## GPU and WASM Backends
> L143: |`deepbox/ml`|Linear models, trees, ensembles, SVM, neighbors, Naive Bayes, clustering, manifold, pipelines, model

## 星数曲线

```mermaid
xychart-beta
    title "jehaad1/Deepbox 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5beb9fa29789` · [字段定义](../../DATASET.md)*
