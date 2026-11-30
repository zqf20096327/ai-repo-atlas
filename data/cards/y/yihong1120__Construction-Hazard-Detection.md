# yihong1120/Construction-Hazard-Detection

⭐ 352 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/yihong1120/Construction-Hazard-Detection) · [官网](https://visionnaire-cda17.web.app/) · 个人维护 · 中文 README

**面向工地安全的 YOLO 视频危险行为检测系统**

从 RTSP/HTTP/本地视频实时检测工人未戴安全帽、未穿反光背心、进入锥桶圈定禁区和靠近机械/车辆等违规，输出标注画面、证据图片与通知，支持八种语言标签。由 Python 服务（FastAPI、多进程摄像头与共享 YOLO worker、outbox 通知分发）、独立 Rust 推理管线（TensorRT/ONNX Runtime）、Flutter 应用与违规记录等服务器组成；权重从 Hugging Face 下载，数据集来自 Roboflow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO 检测安全帽/背心缺失与机械邻近等违规
- HDBSCAN 对安全锥坐标聚类生成监控区域
- 多进程架构：摄像头进程共享 YOLO worker 与 outbox 分发
- 独立 Rust 管线支持 TensorRT 推理与无 GPU 的规则示例

## 适用场景

- 接入工地摄像头实时识别未戴安全帽/背心
- 用锥桶划定禁区并在人员进入时告警
- 回看违规录像与证据图片

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L27: From a live camera feed, the system flags missing protective equipment, workers entering restricted areas, and work
> L41: `main.py` loads PostgreSQL or JSON configuration, supervises camera processes

## 星数曲线

```mermaid
xychart-beta
    title "yihong1120/Construction-Hazard-Detection 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 347 --> 355
    line [349, 351, 348, 350, 352, 353, 354, 352, 353, 352, 352]
```

2026-10-28 349 → 2026-11-30 352（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4c357d1f017d` · [字段定义](../../DATASET.md)*
