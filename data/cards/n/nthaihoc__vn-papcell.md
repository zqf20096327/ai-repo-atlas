# nthaihoc/vn-papcell

⭐ 5 · CC-BY-4.0 · 推送 2026-12-19 · [GitHub](https://github.com/nthaihoc/vn-papcell) · [官网](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast) · 组织维护

**越南单细胞宫颈细胞学数据集，服务宫颈癌筛查研究**

由越南 IAST/ICTU 与太原 A 医院病理科合作发布的开源医学影像数据集，包含 22,434 张单细胞宫颈细胞学图像（Pap 涂片），按 Bethesda 系统标注为 5 类，经执业病理医师独立标注并做 PII 去标识。数据按固定种子分层抽样划分为 70/15/15 训练/验证/测试集，通过 Kaggle API 下载，README 另附 v1.0 队列上的集成学习与迁移学习历史基线结果及引用文献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22,434 张单细胞图像，按 Bethesda 5 类标注
- 执业病理医师独立标注并做 PII 去标识
- 70/15/15 固定种子分层划分，类别比例保持
- 经 Kaggle API 一条命令下载解压

## 适用场景

- 训练和评测宫颈细胞学分类的深度学习模型
- 构建宫颈癌筛查相关的计算机视觉基线
- 医学影像教学与数据集基准研究

## 场景标签

 · 领域:医疗健康/医学影像数据集

## 证据(README 行号)

> L5:  A Large-Scale Vietnamese Single-Cell Cervical Cytology Dataset
> L18: **VN-PapCell** (initially published on Kaggle as `CC-VN2025`) is an open-source medical imaging dataset of single-c

## 星数曲线

```mermaid
xychart-beta
    title "nthaihoc/vn-papcell 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `728d0da3f03a` · [字段定义](../../DATASET.md)*
