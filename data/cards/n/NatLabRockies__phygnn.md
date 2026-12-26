# NatLabRockies/phygnn

⭐ 103 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/NatLabRockies/phygnn) · [官网](https://natlabrockies.github.io/phygnn/) · 组织维护

**帮科研开发者构建带物理约束损失项的神经网络**

phygnn 是一个 Python 库，通过在传统神经网络损失函数中加入可自定义的物理/理论约束损失项，引导模型学习物理一致性。面向科学软件开发者与数据科学家，支持回归、分类及 GAN 等应用场景，README 给出卫星云光学属性预测与辐射传输模型结合的实际用法。安装依赖 conda 创建环境后 pip 安装，测试支持 Python 3.10–3.13，提供文档站、示例 notebook 与 Binder 云端运行入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在损失函数中加入可自定义的物理约束损失项
- 支持回归、分类与 GAN 应用示例
- 提供 Binder 云端 Jupyter 免安装运行示例
- 由美国国家可再生能源实验室（NREL）开发，附 Zenodo DOI 引用

## 适用场景

- 训练深度模型时强制输出符合物理规律的预测
- 用物理损失函数扩展训练数据或引入已知理论输出
- 对理论模型进行基于实测数据的校正

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L34: This implementation of physics-guided neural networks augments a traditional
> L37: phygnn enables scientific software developers and data scientists to easily
> L98:  i. ``pip install NLR-phygnn``

## 星数曲线

```mermaid
xychart-beta
    title "NatLabRockies/phygnn 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-26"]
    y-axis "stars" 101 --> 104
    line [102, 103, 103]
```

2026-11-27 102 → 2026-12-26 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fa94e1d0ba88` · [字段定义](../../DATASET.md)*
