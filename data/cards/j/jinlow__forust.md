# jinlow/forust

⭐ 101 · Rust · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/jinlow/forust) · [官网](https://jinlow.github.io/forust/) · 个人维护

**Rust 实现的轻量梯度提升决策树库，含 Python 封装**

用 Rust 编写算法、提供 Python 封装的梯度提升决策树包，实现与 XGBoost 相同的算法。核心类 GradientBooster 支持多种目标函数，训练后可用于预测；支持 GOSS 采样加速大数据集训练、单调约束、文本/JSON 形式导出树结构、partial dependence 与特征重要性计算，模型以 JSON 保存和加载。提供 PyPI 安装与 Crates.io 的 Rust 依赖引入方式。作者自述开发动机包括理解 XGBoost 算法和在更小代码库中试验新特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 实现、Python 封装，实现与 XGBoost 相同算法
- GOSS 采样加速大数据集训练（LightGBM 所用方法）
- 支持 monotone_constraint 单调约束
- text_dump/json_dump 导出树结构，模型以 JSON 保存/加载

## 适用场景

- 在 Python 中训练梯度提升决策树模型并做预测
- 在 Rust 项目中直接使用梯度提升算法
- 需要施加特征单调约束的建模场景
- 查看树结构与特征重要性以理解模型

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L6: Forust, is a lightweight package for building gradient boosted decision tree ensembles. All of the algorithm code is
> L30: The `GradientBooster` class is currently the only public facing class in the package, and can be used to train grad

## 星数曲线

```mermaid
xychart-beta
    title "jinlow/forust 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04"]
    y-axis "stars" 96 --> 102
    line [97, 98, 99, 100, 101, 101]
```

2026-11-01 97 → 2026-12-04 101（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `cb910de771ec` · [字段定义](../../DATASET.md)*
