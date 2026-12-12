# prs-eth/Popcorn

⭐ 47 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/prs-eth/Popcorn) · [官网](https://popcorn-population.github.io/) · 组织维护

**由卫星影像与少量普查计数生成高分辨率人口分布图**

POPCORN 是 ETH Zürich 与 EPFL 发布的人口制图方法（RSE 2024 论文配套代码）：以 Sentinel-1/Sentinel-2 免费卫星影像为输入，用少量普查区聚合人口计数弱监督校准，神经网络输出 10m 分辨率的人口图，同时给出建成区与建筑占用率显式图。仓库提供数据下载管线（Google Earth Engine 与 Microsoft Planetary Computer）、预处理数据集、预训练模型、推理与训练脚本。完整实验可在 24GB 显存内运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅用 Sentinel-1/2 影像与少量普查计数做弱监督训练
- 输出 10m 分辨率人口图及建成区、建筑占用率解释图
- 提供 GEE 与无需认证的 MPC 两条数据下载管线
- 预训练模型覆盖瑞士、卢旺达、波多黎各等区域

## 适用场景

- 在普查数据稀缺地区生成人口分布图
- 重复运行模型追踪区域人口变化
- 复现论文数据管线或训练新区域模型

## 场景标签

`图像视频处理` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L41: To address it we have developed POPCORN, a population mapping method whose only inputs are free, globally available
> L61: The core of our method is a neural network model, termed POPCORN. That model has two components: (1) a pre-trained,
> L63: The model operates at the full Sentinel-1/-2 resolution, i.e., its output has a nominal spatial resolution of 10m. 

## 星数曲线

```mermaid
xychart-beta
    title "prs-eth/Popcorn 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-11-13 47 → 2026-12-12 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `55697d14f327` · [字段定义](../../DATASET.md)*
