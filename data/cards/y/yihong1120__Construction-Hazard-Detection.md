# yihong1120/Construction-Hazard-Detection

⭐ 352 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/yihong1120/Construction-Hazard-Detection) · [官网](https://visionnaire-cda17.web.app/) · 个人维护 · 中文 README

**给工地安全团队：YOLO 视频检测未戴安全帽/背心等危险行为并告警**

用 YOLO 分析施工现场实时视频，检测缺失安全帽与安全背心、人员进入禁区、靠近机械或车辆、机械靠近电线杆等危险情形；HDBSCAN 对安全锥坐标聚类生成监控区域，后处理算法改进检测精度。提供 Python 摄像头服务（uv 安装、Redis/PostgreSQL/MediaMTX 配合）与独立 Rust 管线（TensorRT/CUDA GPU 推理）两种运行时，支持 RTSP/HTTP/本地视频输入，告警与界面覆盖中英法泰等多语言。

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

- YOLO 检测安全帽、安全背心、禁区闯入与机械接近等危险
- HDBSCAN 聚类安全锥坐标生成监控区域
- Python 与 Rust（TensorRT/CUDA）双运行时，支持 RTSP/本地视频
- 提供 YOLO 推理 API 与 MCP server 供外部工具调用

## 适用场景

- 工地摄像头实时监测工人是否佩戴安全帽与背心
- 用安全锥划定禁区并检测工人闯入
- 管理多个站点的摄像头并回看违规记录与图片
- 通过 API 将检测器接入其他工具

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Construction Hazard Detection** analyses live construction-site video with YOLO. Site teams can watch annotated fe
> L42: |Standalone Rust pipeline|Build `construction-pipeline` with TensorRT, CUDA and OpenCV for GPU inference. Configure

## 星数曲线

```mermaid
xychart-beta
    title "yihong1120/Construction-Hazard-Detection 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-15", "2026-12-16"]
    y-axis "stars" 350 --> 355
    line [354, 352, 353, 352, 351, 352, 352]
```

2026-11-17 354 → 2026-12-16 352（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ce47b2c6604e` · [字段定义](../../DATASET.md)*
