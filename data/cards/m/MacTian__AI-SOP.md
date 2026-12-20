# MacTian/AI-SOP

⭐ 34 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MacTian/AI-SOP) · 个人维护 · 中文 README

**给制造/质检团队的实时视觉 SOP 合规监控参考应用**

端到端参考实现：接入 USB/RTSP 摄像头流，用 YOLO26 检测、MediaPipe 手部关键点与 LSTM 时序动作识别判定 SOP 步骤完成，配合超时状态机、多级告警、SHA-256 审计链、RBAC、SQLite 记录与 Vue 实时仪表盘；内置 SOP 编辑器、数据标注与模型训练、签名 Webhook/MQTT/OPC UA 事件输出及视频基准 CLI。提供 Docker 演示与部署路径；README 明确其为试点/参考实现，未经生产认证，不得用作安全联锁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YOLO26 + MediaPipe + LSTM 时序识别，多尺度窗口投票与 Top-3 候选展示
- SOP 状态机、超时监督、连续帧确认与多级告警
- 内置标注、训练、模型管理与离线视频 SOP 分析
- 签名 Webhook、MQTT、OPC UA/Modbus 桥接与死信重放

## 适用场景

- 给装配/质检流程搭建 SOP 合规检测原型
- 无摄像头用 mock 模式跑通完整应用做学习评估
- 把 SOP 事件对接 MES/PLC/MQTT 自动化链路
- 用内置标注与训练替换演示模型适配自有流程

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Turn camera feeds into real-time SOP compliance signals.**
> L20: AI SOP Monitor is an open-source, end-to-end reference application for real-time SOP compliance monitoring. It comb
> L84: - **YOLO26 Object Detection** — Default real-time detector for 80 object classes, with legacy YOLOv8 model support 

## 星数曲线

```mermaid
xychart-beta
    title "MacTian/AI-SOP 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 18 --> 35
    line [19, 20, 24, 25, 27, 28, 30, 33, 34, 34]
```

2026-11-27 19 → 2026-12-20 34（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7f4cd80359a2` · [字段定义](../../DATASET.md)*
