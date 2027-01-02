# KietzmannLab/pyavs

⭐ 14 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/KietzmannLab/pyavs) · [官网](https://www.kietzmannlab.uni-osnabrueck.de/avs/) · 组织维护

**神经科学数据集 AVS 的配套 Python 访问与处理库**

pyAVS 是 Active Visual Semantics (AVS) 数据集的配套 Python 包。AVS 数据集记录了 5 名参与者自由探索自然场景时的 MEG、眼动追踪与结构 MRI 数据。该包提供数据加载（pyavs.open_remote 按需从 AWS S3 下载子集）、MEG 预处理（ICA、滤波、Maxwell 滤波）、眼动事件处理、源重建等功能，含 AVSComposer 高层工作流、函数式 API 与命令行界面，并支持 BIDS 术语转换。仓库另附研究分析管线、示例与 pytest 测试。面向使用该数据集的神经科学研究者。未发布至 PyPI，需从 GitHub 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AVSComposer 高层入口：MEG 与眼动数据融合、ICA、分块拼接、事件对齐与 epoch 构建
- 数据子集可经 AWS S3 按需下载，无需账号或凭据
- 提供源重建工具链（正演模型、beamformer、ROI 提取）
- BIDS 术语与 AVS 约定之间的转换支持

## 适用场景

- 加载与预处理 AVS 数据集的 MEG 与眼动数据
- 构建注视锁定的 MEG epoch 并进行源重建分析
- 运行编码模型、RSA 等神经数据分析管线

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: **pyAVS** is the companion Python package for the **Active Visual Semantics (AVS) dataset**:
> L7: MEG, eye tracking, and structural MRI recorded while participants freely explored natural
> L85: `AVSComposer` is the high-level entry point for MEG + eye-tracking fusion: it loads MEG

## 星数曲线

```mermaid
xychart-beta
    title "KietzmannLab/pyavs 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3a71b0509c85` · [字段定义](../../DATASET.md)*
