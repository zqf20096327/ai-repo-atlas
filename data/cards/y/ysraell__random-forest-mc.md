# ysraell/random-forest-mc

⭐ 54 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ysraell/random-forest-mc) · 个人维护

**给数据科学工作者用的动态选树蒙特卡洛随机森林多分类库**

实现 RF-TSMC 变体的 Python 库：通过蒙特卡洛模拟做间接优化的动态树选择，用于多分类任务，支持不平衡类别与缺失数据（训练与预测阶段）。v1.5.0 起提供 C++17/nanobind 与纯 Python 双引擎，API 与序列化格式互通，模型可经 model2dict/dict2model 互换；支持已训练模型合并以缓解新数据偏置，并提供特征重要性、决策阈值调优等方法。经 pip 安装或从源码编译 C++ 扩展安装。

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

- 基于蒙特卡洛模拟的动态树选择随机森林（RF-TSMC）
- C++17 与纯 Python 双引擎，API 与序列化 100% 互通
- 支持类别不平衡与缺失数据的训练/预测
- 模型合并（merge）与特征重要性、阈值调优等方法

## 适用场景

- 做类不平衡数据集的多分类建模
- 对含缺失值的数据进行训练与预测补全
- 将新旧训练的森林模型合并以纳入新数据
- 阅读纯 Python 代码学习模型实现细节

## 场景标签

 · 领域:数据科学/机器学习

## 证据(README 行号)

> L6: This project is about use Random Forest approach for *multiclass classification* using a dynamic tree selection Mont
> L10: This version of Random Forest makes the selection of trees based on indirect optimization via Monte Carlo simulatio
> L18: Starting in **v1.5.0**, `random-forest-mc` provides two full implementations with 100% API and serialization parity

## 星数曲线

```mermaid
xychart-beta
    title "ysraell/random-forest-mc 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-06", "2026-12-08"]
    y-axis "stars" 51 --> 55
    line [52, 54, 54]
```

2026-11-08 52 → 2026-12-08 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `929f6ad0c19d` · [字段定义](../../DATASET.md)*
