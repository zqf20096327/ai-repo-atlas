# cvg/Hierarchical-Localization

⭐ 4,302 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/cvg/Hierarchical-Localization) · 组织维护

**视觉定位工具箱：研究者做 6-DoF 位姿估计与 SfM 重建**

hloc 是模块化视觉定位工具箱，实现 Hierarchical Localization，结合图像检索与特征匹配输出 6-DoF 位姿，并支持用 SuperPoint+SuperGlue 运行 Structure-from-Motion 为自有数据生成参考位姿。面向视觉定位研究者与开发者，提供多基准数据集 pipeline 脚本、可扩展的特征提取/匹配接口、日志与可视化调试工具。依赖 Python>=3.10、PyTorch>=2.0 与 pycolmap，v1.3 起不再需要安装 COLMAP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多种特征提取器（SuperPoint/ALIKED/DISK/SIFT 等）与匹配器（SuperGlue/LightGlue/LoFTR）
- 提供 Aachen、InLoc 等 7 个数据集的端到端 pipeline 脚本
- 可插入自定义局部特征、匹配器与图像检索方法
- 提供 Colab 在线 demo 与 Docker 镜像

## 适用场景

- 在 Aachen/InLoc 等基准上复现视觉定位结果
- 为自有图像数据集运行 SfM 重建并定位查询图像
- 评测自研特征或检索方法在定位任务上的表现
- 机器人/AR 场景中估计查询图像的相机位姿

## 场景标签

 · 领域:计算机视觉/三维定位

## 证据(README 行号)

> L3: This is `hloc`, a modular toolbox for state-of-the-art 6-DoF visual localization. It implements Hierarchical Localiz
> L8: - Run Structure-from-Motion with SuperPoint+SuperGlue to localize with your own datasets
> L85: - Supported local feature extractors: SuperPoint, ALIKED, DISK, and SIFT / SOSNet / HardNet.

## 星数曲线

```mermaid
xychart-beta
    title "cvg/Hierarchical-Localization 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4269 --> 4305
    line [4272, 4275, 4278, 4281, 4284, 4286, 4288, 4287, 4288, 4290, 4292, 4294, 4293, 4294, 4295, 4296, 4295, 4297, 4302]
```

2026-12-01 4,272 → 2026-12-31 4,302（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bf3022f5a992` · [字段定义](../../DATASET.md)*
