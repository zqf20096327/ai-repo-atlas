# yihong1120/Construction-Hazard-Detection

⭐ 353 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/yihong1120/Construction-Hazard-Detection) · [官网](https://visionnaire-cda17.web.app/) · 个人维护 · 中文 README

**给工地安全团队用 YOLO 视频检测违规并告警的系统**

对工地摄像头实时视频流运行 YOLO 检测，识别未戴安全帽、未穿反光背心、进入限制区、靠近机械/车辆等违规，并在画面上叠加标注，事件经 PostgreSQL 存证后推送通知。限制区由 HDBSCAN 对安全锥坐标聚类生成，另有后处理算法提升检测精度；提供 Python 摄像头服务（uv/CPython，配合 MediaMTX 与 Redis）与独立 Rust 管线（TensorRT/CUDA/OpenCV）两种运行时，配套 Flutter 客户端与 MCP 服务器接口，界面与通知支持繁简中文、英法泰越印尼日八种语言。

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

- YOLO 检测多类工地违规并生成带标注画面与告警
- HDBSCAN 用安全锥坐标聚类生成监控限制区
- Python 共享 worker 与独立 Rust/TensorRT 管线两种部署方式
- 对外提供 YOLO 推理 API 与 MCP 服务器，支持 Firebase 推送

## 适用场景

- 在工地摄像头接入后实时发现未戴安全帽/反光背心的工人
- 用安全锥划定限制区并监测工人闯入
- 通过 API 或 MCP 从其他工具调用检测器
- 审查违规记录与事件截图并推送通知

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Construction Hazard Detection** analyses live construction-site video with YOLO. Site teams can watch annotated fe
> L42: |Standalone Rust pipeline|Build `construction-pipeline` with TensorRT, CUDA and OpenCV for GPU inference. Configure
> L76: |Call the detector from another tool|YOLO inference API · Model Context Protocol (MCP) server|

## 星数曲线

```mermaid
xychart-beta
    title "yihong1120/Construction-Hazard-Detection 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 350 --> 355
    line [354, 352, 353, 352, 351, 352, 353, 353]
```

2026-11-20 354 → 2026-12-19 353（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `858d468eafda` · [字段定义](../../DATASET.md)*
