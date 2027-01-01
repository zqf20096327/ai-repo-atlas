# DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation

⭐ 41 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation) · [官网](https://zhengshuntian.github.io/) · 组织维护

**ICML 2026 论文代码库：毫米波雷达人体姿态估计模型 PULSE**

PULSE 是 mmWave 雷达人体姿态估计模型的官方实现，随 ICML 2026 论文发布。模型将多普勒频谱作为运动提示，经置信门控与局部交叉注意力后回归 3D 关节坐标，提供单帧（1F）与多帧（KF）两个版本，各 12.4M 参数，支持作为插件替换 mmDiff/milliMamba 的前端融合。提供一键测试脚本、预处理/训练分步脚本、Python 推理接口与预训练权重，在 HuPR、XRF55、mmRadPose 三个数据集上评测；附新手教程与 Colab 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从雷达 RAD 张量到 3D 关节坐标的完整推理与训练管线（run.py 一键运行）
- 预训练权重随 git clone 附带，也在 Hugging Face 上提供，两行加载无需准备数据
- 可作为插件嵌入 mmDiff/milliMamba 等骨干网络的前端融合
- 提供面向 mmWave 新手的逐步教程与 Colab 运行环境

## 适用场景

- 复现论文中 mmWave 人体姿态估计的评测结果
- 在自己的雷达数据上训练或微调 PULSE 模型
- 在自己的代码中加载模型进行 3D 姿态预测
- 为雷达感知新手学习从原始信号到 3D 姿态的流程

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L19: **PULSE** (Prompting Using Local Spectral Estimates) reconceptualises Doppler as a *screened motion prompt* rather 
> L104:    python run.py --data data/mmRadPose_rawdata

## 星数曲线

```mermaid
xychart-beta
    title "DandongExpress/Doppler-Prompting-for-Stable-mmWave-based-Human-Pose-Estimation 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 37 --> 42
    line [38, 40, 41, 41]
```

2026-12-24 38 → 2027-01-01 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `080122abeed8` · [字段定义](../../DATASET.md)*
