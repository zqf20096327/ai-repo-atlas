# eegdash/EEGDash

⭐ 93 · Python · BSD-3-Clause · 推送 2026-12-02 · [GitHub](https://github.com/eegdash/EEGDash) · [官网](http://eegdash.org/) · 组织维护

**为神经科学研究者提供 985+ BIDS 格式脑电数据集的目录与 Python 库**

EEG-DaSh 是数据共享档案与 Python 库：索引来自 OpenNeuro、NEMAR 及合作实验室的 985+ 个 BIDS 格式数据集，覆盖 EEG、iEEG、MEG、fNIRS、EMG 五类模态，含 49,000+ 名被试、315,000+ 条记录，被试包括健康对照与多种临床群体。查询结果返回 PyTorch Dataset，可直接接入 PyTorch DataLoader；数据集兼容 braindecode 预处理流程。要求 Python 3.11+，通过 pip 安装，BSD-3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引 985+ BIDS 格式数据集，覆盖 EEG/iEEG/MEG/fNIRS/EMG
- 查询返回 PyTorch Dataset，直接接入 DataLoader
- 兼容 braindecode 的预处理流程
- 提供在线目录浏览（eegdash.org）

## 适用场景

- 为深度学习模型训练批量获取标准化脑电数据集
- 查找特定临床群体（如癫痫、ADHD）的神经生理数据
- 复用 braindecode 流程做数据预处理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: EEG-DaSh is a data-sharing archive and Python library for 950+ BIDS-first EEG, iEEG, MEG, fNIRS, and EMG datasets c
> L15: The catalog indexes 985+ BIDS-formatted datasets across 49,000+ participants and 315,000+ recordings from OpenNeuro

## 星数曲线

```mermaid
xychart-beta
    title "eegdash/EEGDash 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-12-05"]
    y-axis "stars" 88 --> 94
    line [90, 89, 90, 92, 93, 93]
```

2026-11-02 90 → 2026-12-05 93（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `21eacb8a52b6` · [字段定义](../../DATASET.md)*
