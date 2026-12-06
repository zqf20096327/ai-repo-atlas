# Easonyesheng/A2PM-MESA

⭐ 172 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Easonyesheng/A2PM-MESA) · 个人维护 · 中文 README

**给点匹配器先匹配区域再配点的研究框架**

A2PM 系列的 Hydra 实现仓库，收录 SGAM（PR 2026）、MESA（CVPR 2024）与 DMESA（TPAMI 2026）三种区域匹配方法，流程为：先用区域匹配缩减冗余，再在裁剪后的区域对上运行点匹配器，最后以几何区域匹配（GAM/EGAM）融合结果。MESA-free 变体免训练，DMESA 为稠密版本。仓库以 git submodule 形式集成 SAM 与 7 种点匹配器适配器，预训练权重需自行下载，面向做特征匹配、SfM/SLAM 研究的科研用户。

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

- plug-and-play、matcher-agnostic：任何输出 2D 对应关系的点匹配器可封装为适配器，无需重训练，仓库内置 7 种集成
- 三种区域匹配器（SGAM/MESA-free/DMESA），组件均为 class+yaml 组合，可用一行配置拼接
- 提供 ScanNet1500/MegaDepth1500 数据加载器、位姿 AUC/MMA 评测脚本与基准 shell 脚本
- 支持 SAM 与 SAM2 作为分割预处理

## 适用场景

- 在高分辨率图像、大视角或尺度变化下增强现有点匹配器的对应点输出
- 在 ScanNet1500/MegaDepth1500 上复现位姿估计基准数字
- 为自己的点匹配器接入区域匹配前端
- SfM/SLAM 前端的特征对应生成实验

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L4:  A training-free, plug-and-play framework that boosts any point matcher on high-resolution images and large viewpoin
> L18: This repository is the official, Hydra-based implementation of the **A2PM** family:
> L147: - Adapters live in `point_matchers/` (each subclasses `AbstractPointMatcher` and implements a single `match()` met

## 星数曲线

```mermaid
xychart-beta
    title "Easonyesheng/A2PM-MESA 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 171 --> 173
    line [172, 172]
```

2026-11-06 172 → 2026-12-06 172（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `49b110fbaf0c` · [字段定义](../../DATASET.md)*
