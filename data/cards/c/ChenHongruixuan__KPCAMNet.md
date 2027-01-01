# ChenHongruixuan/KPCAMNet

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ChenHongruixuan/KPCAMNet) · 组织维护

**面向遥感研究者的无监督高分辨率影像变化检测方法库**

实现 IEEE TCYB 2022 论文提出的 KPCA-MNet：用核主成分分析从双时相 VHR 影像自身学习卷积核，无需标注训练数据即可输出二类与多类变化图，CPU 上处理 1000×1000 像素耗时不到半分钟。Python 包统一封装本方法与 14 个对比方法（CVA、MAD、SFA、SAE 等），内置武汉三组约 19MB 影像数据集，提供命令行运行、自定义影像输入、Python API、参数网格调优与批量基准测试。实测环境为 Linux + Python 3.12，不依赖 GDAL 与 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无监督变化检测：卷积核从双时相影像自身经 KPCA 学习，无需标注
- 统一接口内含 15 种方法（KPCA-MNet 与 14 个对比方法）与 3 个内置数据集
- 支持 GeoTIFF/PNG/JPEG/NPY 自定义影像输入，输出带地理参考的变化图
- 提供 `python -m kpcamnet tune` 参数调优与 `benchmark` 全量基准命令

## 适用场景

- 对前后两期高分辨率遥感影像做无监督变化检测
- 在自己的影像上复现并对比 15 种变化检测方法
- 把 KPCAConv 层作为特征提取器用于其他任务
- 向 data/ 目录添加自定义数据集或向 methods/ 添加新方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: * **Finds changes without any labels**: KPCA-MNet learns its convolution kernels from the two images themselves, wi
> L17: * **Binary and multi-class change detection**: it shows where something has changed, and tells different classes of
> L62: Tested on Linux with Python 3.12. GDAL and PyTorch are not needed.

## 星数曲线

```mermaid
xychart-beta
    title "ChenHongruixuan/KPCAMNet 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-12-31 77 → 2027-01-01 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7505483a9513` · [字段定义](../../DATASET.md)*
