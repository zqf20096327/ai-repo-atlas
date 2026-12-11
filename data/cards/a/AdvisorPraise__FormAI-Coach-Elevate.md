# AdvisorPraise/FormAI-Coach-Elevate

⭐ 87 · 推送 2026-12-10 · [GitHub](https://github.com/AdvisorPraise/FormAI-Coach-Elevate) · 组织维护

**给开发者与自托管者的健身动作轨迹预测引擎**

开源的动作预测核心：在相机画面上运行时序卷积结构（TCL），基于最近 12 帧预测关节轨迹与风险（如膝内翻概率），在动作完成前发出预警；支持肌肉疲劳建模、动作幅度预测、14 种语言语音提示与可搜索的训练时间线。所有推理在本地运行，数据不上传云端。面向开发者、生物力学研究者与自托管者，通过 Python 3.11+ 环境、CUDA GPU（或 CPU）与 Node.js 仪表盘运行；预训练权重按路线图尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TCL 时序引擎基于 12 帧上下文预测关节轨迹与动作风险
- 可插拔 PoseProvider 接口，支持接入 MediaPipe/OpenPose/自定义姿态估计模型
- 多源采集：RTSP 流、USB 摄像头或预录视频，含镜头畸变校正
- 本地推理隐私优先，端到端延迟低于 30ms（RTX 3060）/100ms（笔记本 CPU）

## 适用场景

- 力量训练时在动作变形前获得预警提示
- 物理治疗诊所客观跟踪患者康复动作进展
- 分析舞蹈、武术等连续动作的流畅度评分

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L17: This repository is the complete, open-source core of that predictive engine, built for developers, biomechanists, a
> L21: While FormAI analyzes *live* form, MotionScope AI runs a **temporal convolutional lattice** (TCL) over your last 12
> L42: Don't want the default TCL? Implement your own pose estimator (e.g., MediaPipe, OpenPose, custom TensorFlow Hub mod

## 星数曲线

```mermaid
xychart-beta
    title "AdvisorPraise/FormAI-Coach-Elevate 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-10 87 → 2026-12-11 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `956a6ae8fd84` · [字段定义](../../DATASET.md)*
