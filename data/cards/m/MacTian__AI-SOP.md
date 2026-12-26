# MacTian/AI-SOP

⭐ 36 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MacTian/AI-SOP) · 个人维护 · 中文 README

**给制造业团队的实时视觉 SOP 合规监控系统**

端到端参考应用：接入 USB/RTSP 摄像头，用 YOLO26 目标检测、MediaPipe 手部关键点与 LSTM 时序动作识别判断操作步骤，配合 SOP 状态机、超时监督、多级告警、SHA-256 审计链与 Vue 实时仪表盘，将摄像头画面转为 SOP 合规事件；提供 SOP 可视化编辑器、YOLO 数据标注与训练模块、webhook/MQTT/OPC UA 集成。README 声明为试点/参考实现，未经工业认证，不得作为安全联锁或唯一合规依据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO26 检测 + MediaPipe 手部特征 + LSTM 时序动作识别的组合识别链路
- SOP 状态机与 N 帧命中确认、超时监督、多级告警
- 内置数据标注、模型训练与模型管理模块
- mock 检测模式与 Docker Compose 离线演示，无需摄像头或 GPU

## 适用场景

- 为产线工位原型化 SOP 合规检查流程
- Fork 后替换 SOP 规则搭建自己的工业视觉工作流
- 学习完整的计算机视觉应用工程结构
- 通过视频文件做离线 SOP 合规分析

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L20: AI SOP Monitor is an open-source, end-to-end reference application for real-time SOP compliance monitoring. It comb
> L84: - **YOLO26 Object Detection** — Default real-time detector for 80 object classes, with legacy YOLOv8 model support 

## 星数曲线

```mermaid
xychart-beta
    title "MacTian/AI-SOP 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 18 --> 37
    line [19, 20, 24, 25, 27, 28, 30, 33, 34, 35, 36, 36]
```

2026-11-27 19 → 2026-12-26 36（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `bc4e82837417` · [字段定义](../../DATASET.md)*
