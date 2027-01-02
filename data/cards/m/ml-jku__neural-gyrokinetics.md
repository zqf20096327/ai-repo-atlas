# ml-jku/neural-gyrokinetics

⭐ 43 · Jupyter Notebook · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ml-jku/neural-gyrokinetics) · [官网](https://ml-jku.github.io/blog/2025/gyroswin/) · 组织维护

**为等离子体湍流模拟研究者提供 ML 加速与压缩工具集**

面向科学机器学习与等离子体物理交叉方向研究者的研究代码集合，包含五个组件：GyroSwin（5D 神经代理模型）、PINC（物理信息神经压缩，最高 70,000x）、GyroSplat（5D 快照的 Gaussian/Gabor splat 表示）、GyroFlow（潜空间流匹配采样湍流）与 gyaradax（可微分 JAX 回旋动力学求解器）。模型 checkpoint 与评估数据托管于 Hugging Face Hub，实验通过 Hydra 配置经 main.py 运行训练与评估，README 提供复现论文表格与图表的脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GyroSwin：5D 视觉 Transformer 代理模型，预测湍流输运
- PINC：压缩比最高达 70,000x 并保留物理诊断量
- GyroSplat：5D 快照以 Gaussian/Gabor splat 存储，从 splat 公式计算势与热通量谱
- gyaradax：可微分 JAX 回旋动力学求解器

## 适用场景

- 复现 GyroSwin/PINC/GyroSplat 论文中的评估表格
- 用神经代理模型加速高维等离子体湍流模拟
- 压缩与评估回旋动力学湍流数据的存储表示

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Machine learning tools to accelerate and compress high-dimensional plasma turbulence simulations. A growing collecti
> L14: Researchers at the intersection of scientific machine learning and plasma physics, or anyone working on acceleratin

## 星数曲线

```mermaid
xychart-beta
    title "ml-jku/neural-gyrokinetics 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 44
    line [39, 41, 42, 43, 43]
```

2026-12-03 39 → 2027-01-02 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8d02f815c47f` · [字段定义](../../DATASET.md)*
