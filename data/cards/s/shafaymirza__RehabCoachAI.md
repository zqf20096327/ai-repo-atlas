# shafaymirza/RehabCoachAI

⭐ 11 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/shafaymirza/RehabCoachAI) · 个人维护

**用任意摄像头识别 10 种动作、计数并检查姿势的健身教练**

基于摄像头的运动教练工具：YOLO11-pose 逐帧提取 17 个身体关节点，一个 25.5 万参数的时序卷积网络读取 3 秒运动序列识别动作，按关节角度摆动幅度计数次数，每条姿势规则对应一个关节角度阈值并给出理由。支持深蹲、俯卧撑等 10 种动作；模型首次运行时自动下载，Python 3.10+，无需 GPU。README 明确声明其为运动演示，非医疗器械，不提供医疗建议，且仅深蹲姿势经标注数据评分验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO11-pose 提取 17 关节点 + 255k 参数时序卷积网络识别动作
- 关节角度阈值规则计数与姿势检查，可解释判定理由
- 首次运行自动下载模型，无需 GPU
- 提供 MM-Fit 数据集上的自训练与评估流程

## 适用场景

- 居家健身时用摄像头自动计数深蹲、俯卧撑等动作
- 检查深蹲等动作的姿势是否达标
- 在自备数据上重新训练动作识别模型

## 场景标签

 · 领域:计算机视觉/健身

## 证据(README 行号)

> L3: **An exercise coach in any camera.** It recognises the exercise, counts your reps and checks your form, with no wear
> L24: |1. Pose|YOLO11-pose finds 17 body joints in every frame|
> L29: **Ten exercises:** squats, lunges, push-ups, sit-ups, bicep curls, tricep extensions, dumbbell rows, shoulder press

## 星数曲线

```mermaid
xychart-beta
    title "shafaymirza/RehabCoachAI 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-21 11 → 2026-12-22 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `224738c5c792` · [字段定义](../../DATASET.md)*
