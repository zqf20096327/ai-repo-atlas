# willGuimont/prosac

⭐ 49 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/willGuimont/prosac) · 个人维护

**RANSAC 与 PROSAC 算法的 Python 实现**

提供 RANSAC 与 PROSAC 两个稳健估计算法的 Python 实现，实现参考自 prosac.c。作者在个人博客上给出 PROSAC 算法的原理说明，仓库附带完整示例，在含 80% 外点的 5 参数傅里叶模型上对比两种算法的表现。可通过 pip 安装，也可通过 requirements.txt 从源码安装。README 未说明依赖与维护状态。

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

- RANSAC 与 PROSAC 算法的 Python 实现
- 实现参考自 prosac.c
- 附带含 80% 外点的傅里叶模型对比示例
- 提供算法原理的博客说明链接

## 适用场景

- 在含大量外点的数据上做参数模型拟合
- 学习 RANSAC/PROSAC 算法的实现细节
- 对比 PROSAC 与 RANSAC 的采样策略

## 场景标签

 · 领域:机器学习算法库

## 证据(README 行号)

> L3: This package provides an implementation of the RANSAC and PROSAC algorithms in Python.
> L18: See `examples/fourier_model.py` for a full example comparing PROSAC and RANSAC on a

## 星数曲线

```mermaid
xychart-beta
    title "willGuimont/prosac 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-25 48 → 2026-12-24 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `275454a5a96b` · [字段定义](../../DATASET.md)*
