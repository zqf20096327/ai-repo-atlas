# TomStog/Infrared-BP

⭐ 13 · Python · 推送 2026-12-19 · [GitHub](https://github.com/TomStog/Infrared-BP) · 个人维护

**非接触红外视频血压估算研究的数据集与拟合代码**

发布于两篇非接触血压估算论文（红外运动放大面部视频/额头与手掌红外视频）的数据集仓库，附配套数据处理代码。流程为：采集红外摄像头视频并拍摄 RGB 截图，用检测程序获取面部与手部 ROI 坐标（MATLAB 格式），在 MATLAB 中裁剪 ROI，施加欧拉视频放大，运行 PTT 估算程序生成 CSV，再用 GAM 与回归脚本拟合参考血压值。数据集通过外部链接查看下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供论文所用数据集的外部下载链接
- 从视频采集到血压拟合的完整流程步骤
- 提供 GAM 与回归器两类拟合脚本（blood_pressure_gam.py / regressors_bp.py）
- 流程依赖 MATLAB 与欧拉视频放大

## 适用场景

- 复现论文中的非接触血压估算实验
- 在自己的红外面部视频数据上运行 PTT 与血压拟合流程
- 研究欧拉视频放大在生理信号提取中的应用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: The dataset used for the "Non-Contact Blood Pressure Estimation using infrared motion magnified facial video" public
> L5: # Steps

## 星数曲线

```mermaid
xychart-beta
    title "TomStog/Infrared-BP 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-20 13 → 2026-12-23 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f806c4f9e5e1` · [字段定义](../../DATASET.md)*
