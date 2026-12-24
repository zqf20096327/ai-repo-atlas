# eulercodes/Loom

⭐ 6 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/eulercodes/Loom) · [官网](https://eulercodes.github.io/Loom/) · 个人维护

**可视化搭建并运行 ML 管线的桌面应用，附带 LLM 检查**

Loom 是一个 Qt 6 桌面应用：为指定包创建 Python 虚拟环境，扫描其中的公开类与函数生成可搜索的"积木"库，在画布上拖拽连线组成管线并执行，逐步显示时间、形状与统计量。内置离线规则检查数据泄漏、NaN/Inf、发散训练与瓶颈，可选由用户选择的 LLM 做深入审查。也支持把自定义 Python 代码转为积木、组装并训练 torch 模型、用 ONNX Runtime 逐算子追踪 .onnx 文件。提供 Linux/Windows/macOS 安装包，源码构建需 Qt 6.2+、CMake 与 C++17 编译器；运行还需机器上有 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 scikit-learn/torch/xgboost 等包，生成约 900 个可拖拽积木
- 管线运行时逐积木报告时间、形状、直方图与统计量
- 离线规则检查数据泄漏、NaN/发散训练、瓶颈（单步≥40% 运行时间告警）
- 打开 .onnx 文件逐算子显示真实 kernel 时间与权重统计

## 适用场景

- 用节点画布组装并训练模型，替代笔记本中不可见的结构
- 检查管线是否在划分前拟合了 scaler 等造成数据泄漏
- 定位管线中耗时的瓶颈步骤
- 可视化检查 ONNX 模型的算子与张量形状

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L10: **Loom** is a desktop app for building machine learning pipelines out of bricks. It creates a Python virtual enviro
> L29: - **Leakage, numerics and training checks.** Fast offline rules on every pipeline; an LLM adds a deeper review with
> L23: - **Environments handled for you.** Create a venv, `pip install`, list installed packages, all from the app.

## 星数曲线

```mermaid
xychart-beta
    title "eulercodes/Loom 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-14 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `a09a3779c289` · [字段定义](../../DATASET.md)*
