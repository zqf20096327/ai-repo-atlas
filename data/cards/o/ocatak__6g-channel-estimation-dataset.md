# ocatak/6g-channel-estimation-dataset

⭐ 64 · Jupyter Notebook · CC-BY-4.0 · 推送 2026-11-30 · [GitHub](https://github.com/ocatak/6g-channel-estimation-dataset) · 组织维护

**面向无线安全研究的6G信道估计对抗攻击数据集**

伴随 IEEE Access 论文发布的研究资源：提供基于 MATLAB 5G Toolbox「Deep Learning Data Synthesis for 5G Channel Estimation」示例生成的信道估计数据集（256 组训练数据，每组 612 子载波 × 14 OFDM 符号，含 TDL 时延谱、多普勒频移、SNR 等参数变化），配套 Jupyter Notebook 与防御蒸馏（defensive distillation）对抗攻击缓解方法的实现。面向研究 5G/6G 网络中深度学习信道估计模型对抗鲁棒性的科研人员。数据集以 CC BY 4.0 许可发布，引用需标注论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MATLAB 5G Toolbox 生成的信道估计训练数据集（256 组、612×14 资源网格）
- 防御蒸馏对抗攻击缓解方法的 Jupyter Notebook 实现
- 覆盖 TDL-A~E 时延谱、1-300ns 时延扩展、5-400Hz 多普勒、0-10dB SNR 参数范围
- 数据集采用 CC BY 4.0 许可

## 适用场景

- 研究深度学习信道估计模型的对抗攻击脆弱性
- 复现防御蒸馏缓解方法的实验结果
- 获取带信道参数标注的 5G 信道估计训练数据

## 场景标签

`网络安全` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: This research paper focuses on the security concerns of using artificial intelligence in future wireless networks (5
> L39: In this study, the dataset used to train the DL-based channel estimation models is generated through a reference ex
> L48: This dataset is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). You may shar

## 星数曲线

```mermaid
xychart-beta
    title "ocatak/6g-channel-estimation-dataset 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-02 64 → 2026-12-11 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b3d2e6edcc48` · [字段定义](../../DATASET.md)*
