# lucidrains/Dex1B

⭐ 33 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/lucidrains/Dex1B) · 个人维护

**灵巧手抓取位姿生成模型 Dex1B/DexSimple 的 PyTorch 实现**

论文 Dex1B 中 DexSimple 组件的复现仓库：基于带重要性加权自编码器与瓶颈自注意力 PointNet 的模型，生成灵巧手抓取位姿，并提供去偏数据生成（结合物体点特征条件）与采样位姿的梯度后优化接口。附带训练脚本，自动下载并缓存 DexGraspNet 数据集（约 235 MB）。以 pip 包安装，通过 Python API 调用。仓库标注 wip，工作仍在进行中。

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

- DexSimple 模型实现（IWAE + 瓶颈自注意力 PointNet）
- 结合物体点云特征的去偏抓取采样
- 采样位姿的梯度后优化接口
- 训练脚本自动下载缓存 DexGraspNet 数据集

## 适用场景

- 为灵巧手操作研究生成抓取位姿数据
- 复现 Dex1B 论文中的数据生成流程
- 在 DexGraspNet 数据集上训练抓取生成模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of **DexSimple** (with Importance Weighted Autoencoders and bottleneck self-attention in PointNet) an
> L15: ```python

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/Dex1B 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-10", "2026-12-24"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-25 31 → 2026-12-24 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `15562364ac1c` · [字段定义](../../DATASET.md)*
