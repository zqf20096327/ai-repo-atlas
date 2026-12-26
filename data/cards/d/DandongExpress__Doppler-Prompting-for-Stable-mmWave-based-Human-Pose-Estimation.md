# DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation

⭐ 40 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation) · [官网](https://zhengshuntian.github.io/) · 组织维护

**毫米波雷达 3D 人体姿态估计模型 PULSE 的论文代码与权重**

ICML 2026 论文 PULSE 的官方代码库：从毫米波雷达的 range–angle–Doppler 张量回归 3D 人体关节坐标，机制上把 Doppler 作为带置信度门控的局部运动提示，经 tokenization、门控局部交叉注意力与姿态回归四阶段输出结果。提供单帧（1F）与多帧（KF，K=9）两个模型，权重随 git clone 附带，run.py 一条命令完成数据准备、加载与测试，另支持作为 mmDiff/milliMamba 的前端即插组件。数据集 mmRadPose 需从 Zenodo 下载约 71 GB。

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

- 单帧/多帧两个模型，权重半精度随仓库附带，一条命令复现测试
- 置信度门控 + 局部交叉注意力过滤不可靠 Doppler 响应
- 可作为前端 plug-in 替换 mmDiff/milliMamba 的融合模块
- 12.4M 参数模型，测试可在 CPU 上运行

## 适用场景

- 复现论文在 HuPR/XRF55/mmRadPose 上的姿态估计指标
- 在自己的雷达数据上运行或微调 3D 姿态估计模型
- 为现有 mmWave 姿态估计框架替换前端融合模块
- 按教程从原始雷达信号学习到 3D 姿态的完整流程

## 场景标签

 · 领域:无线感知/计算机视觉

## 证据(README 行号)

> L19: **PULSE** (Prompting Using Local Spectral Estimates) reconceptualises Doppler as a *screened motion prompt* rather 
> L40: 4. **Pose regression** — motion-conditioned spatial tokens are processed by stacked transformer layers and a lightw
> L107:  This prepares the data (once, about 15 minutes), builds the models, loads the pre-trained checkpoints and tests t

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 37 --> 41
    line [38, 40, 40]
```

2026-12-24 38 → 2026-12-26 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a0fbd6b43985` · [字段定义](../../DATASET.md)*
