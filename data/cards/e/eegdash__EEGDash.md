# eegdash/EEGDash

⭐ 99 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/eegdash/EEGDash) · [官网](http://eegdash.org/) · 组织维护

**面向脑电研究者的 950+ 数据集目录与 PyTorch 加载库**

EEG-Dash 是一个数据共享档案与 Python 库：索引来自 OpenNeuro、NEMAR 及合作实验室的 985+ 个 BIDS 格式数据集（覆盖 EEG、iEEG、MEG、fNIRS、EMG，49,000+ 被试），查询结果以 PyTorch Dataset 返回，可直接接入 DataLoader 用于模型训练。预处理兼容 braindecode 数据集生态，另支持 SPD 协方差矩阵的黎曼深度学习。要求 Python 3.11+，由 NSF 支持的美以团队合作维护（UCSD 与 Ben-Gurion 大学）。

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

- 索引 985+ BIDS 格式数据集，49,000+ 被试、315,000+ 记录
- 查询返回 PyTorch Dataset，直接适配 DataLoader
- 与 braindecode 预处理生态兼容，含 SPD 矩阵黎曼学习支持
- 提供在线目录浏览（eegdash.org）

## 适用场景

- 为脑电/脑磁深度学习模型训练检索与加载公开数据集
- 按临床群体（癫痫、ADHD、抑郁症等）筛选神经生理数据
- 把 BIDS 格式数据直接接入 PyTorch 训练流程

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: EEG-DaSh is a data-sharing archive and Python library for 950+ BIDS-first EEG, iEEG, MEG, fNIRS, and EMG datasets c
> L19: EEGDash queries return a **PyTorch Dataset**. The format plugs directly into PyTorch's `DataLoader` for batching, s

## 星数曲线

```mermaid
xychart-beta
    title "eegdash/EEGDash 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 92 --> 100
    line [93, 96, 97, 98, 99, 99]
```

2026-11-26 93 → 2026-12-25 99（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fd5943e43edf` · [字段定义](../../DATASET.md)*
