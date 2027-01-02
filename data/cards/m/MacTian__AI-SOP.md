# MacTian/AI-SOP

⭐ 38 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MacTian/AI-SOP) · 个人维护 · 中文 README

**制造业团队的实时摄像头 SOP 合规监控系统**

端到端的实时 SOP 合规监控参考应用：接入 USB/RTSP/HTTP 摄像头与视频文件，用 YOLO26 目标检测加 MediaPipe 手部关键点与 LSTM 时序分类识别操作步骤，配合 SOP 状态机、超时监督、多级告警、截图存档、SQLite 记录、RBAC 与哈希链审计，前端为 Vue 3 实时仪表盘，另提供 SOP 编辑器、标注与模型训练、签名 Webhook、MQTT/OPC UA 集成和视频基准 CLI。支持 Docker 部署与 mock 检测模式，README 声明其非安全联锁，生产部署需独立验证。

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

- YOLO26 目标检测 + MediaPipe 手部关键点 + LSTM 时序动作识别的实时流水线
- SOP 状态机、超时监督、N 帧命中确认与多级告警系统
- 内置 YOLO 数据标注、模型训练与管理功能
- mock 检测模式与 Docker Compose 支持无摄像头/无 GPU 启动

## 适用场景

- 为装配、质检、包装等工序搭建 SOP 合规检查原型
- 替换示例 SOP 并扩展规则以适配自有工业视觉流程
- 离线视频文件的 SOP 合规分析与操作历史追溯
- 作为完整的计算机视觉应用进行学习与二次开发

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L20: AI SOP Monitor is an open-source, end-to-end reference application for real-time SOP compliance monitoring. It comb
> L86: - **YOLO26 Object Detection** — Default real-time detector for 80 object classes, with legacy YOLOv8 model support 
> L34: - Manufacturing, quality, and operations teams prototyping SOP compliance checks

## 星数曲线

```mermaid
xychart-beta
    title "MacTian/AI-SOP 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 24 --> 39
    line [25, 27, 28, 30, 33, 34, 35, 36, 38, 38]
```

2026-12-04 25 → 2027-01-02 38（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c5918bd7eccc` · [字段定义](../../DATASET.md)*
