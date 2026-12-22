# Furox-Art/scientific-computing-system

⭐ 22 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Furox-Art/scientific-computing-system) · [官网](https://furox-art.github.io/scientific-computing-system/) · 个人维护

**零依赖纯 Python 科学计算库，面向科研与工程数值计算**

以纯标准库实现的 Python 科学计算平台，导入名为 cds，包含 34 个子包、35 个公共模块、507 个可调用对象，覆盖线性代数、ODE/PDE 求解、数值积分、优化、统计、蒙特卡洛、信号处理、量子模拟、不确定性量化与单位分析等。提供 cds CLI（13 个子命令）、35 个可运行示例和可选 Streamlit 仪表盘。核心零运行时依赖，NumPy/SciPy 等作为可选后端；README 承认稠密数值性能显著慢于 NumPy。面向需要可复现、可读数值代码的 Python 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖：核心仅需 Python 标准库
- 34 个子包覆盖数值方法、统计、量子模拟、灵敏度分析等领域
- cds 命令行工具含 13 个子命令，含假设生成与 ASCII 绘图
- NumPy/SciPy/statsmodels/Z3 等作为可选后端适配器

## 适用场景

- 教学或阅读场景下学习数值算法实现
- 在无法安装 C 扩展的环境做轻量数值计算
- 为单位兼容性检查和不确定性传播构建可复现工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  A pure-Python computational science platform for numerical methods, modeling, validation, uncertainty, scientific w
> L88: |Machine learning|`cds.ml`|MLP, k-NN, k-means, CART, random forest, boosting, PCA (educational, not production)|
> L100: |NLP (educational)|`cds.nlp`|BPE, embeddings, attention, autograd, MiniGPT|

## 星数曲线

```mermaid
xychart-beta
    title "Furox-Art/scientific-computing-system 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-23 23 → 2026-12-22 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `9e8622862063` · [字段定义](../../DATASET.md)*
