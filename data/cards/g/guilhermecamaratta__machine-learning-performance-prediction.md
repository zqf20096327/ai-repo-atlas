# guilhermecamaratta/machine-learning-performance-prediction

⭐ 4 · Python · 推送 2026-12-27 · [GitHub](https://github.com/guilhermecamaratta/machine-learning-performance-prediction) · 个人维护

**从训练数据量与轮次预测评估误差的非线性回归研究**

以合成数据构建学习曲面代理模型：输入训练样本数与训练轮次，输出评估误差预测，采用带边界约束的非线性最小二乘拟合六个系数。输出面板整合可旋转 3D 曲面、2D 截面、拟合方程与留出测试指标；分析部分使用偏导数做敏感性分析、标量最小化定位最优轮次、积分计算累积误差变化。README 明确说明数据为合成、仅验证对模拟关系的恢复，不训练其他 ML 模型。Python 3.11+ 从源码运行，生成 CSV/JSON/PNG/PDF 到 outputs/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- E(n,t) 六系数非线性回归模型，带边界约束拟合
- 3D 曲面 + 2D 截面 + 留出测试指标的单窗口仪表盘
- 偏导数敏感性、最小化定位最优轮次、积分解释累积误差变化
- 1,152 次模拟运行（18 尺寸 × 16 轮次 × 4 重复）与留出组合分组

## 适用场景

- 研究数据量与训练轮次对评估误差的影响关系
- 教学场景演示微积分（导数/积分/优化）在回归中的应用
- 复现带固定随机种子的合成学习曲线实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A nonlinear regression model that predicts **evaluation error from training set size and training cycles**. The proj
> L9: **The data are synthetic.** This is a reproducible modeling study, not a benchmark of a trained classifier. The fitt

## 星数曲线

```mermaid
xychart-beta
    title "guilhermecamaratta/machine-learning-performance-prediction 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5876ed93b858` · [字段定义](../../DATASET.md)*
