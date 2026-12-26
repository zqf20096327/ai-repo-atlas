# yihong1120/Construction-Hazard-Detection

⭐ 360 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/yihong1120/Construction-Hazard-Detection) · [官网](https://visionnaire-cda17.web.app/) · 组织维护 · 中文 README

**用 YOLO 分析工地视频，检测未戴安全帽/背心等危险行为**

对建筑工地实时视频流运行 YOLO 目标检测，识别未佩戴安全帽/安全背心、人员靠近机械或车辆、进入禁限区域等危险情形；用 HDBSCAN 对安全锥坐标聚类生成监控区域，后处理算法改进检测精度。Python 摄像头服务共享 YOLO worker，经 MediaMTX 提供实时画面、Redis 传递告警元数据、SQLite outbox 排队上传证据，并通过 Firebase 发送通知。界面与通知支持多语言，提供 Flutter 客户端与 MCP server 接入。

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

- YOLO 检测缺失安全帽/背心、靠近机械车辆、进入禁限区域等危险
- HDBSCAN 聚类安全锥坐标划定监控区域
- MediaMTX 实时画面 + Redis 告警 + SQLite outbox 证据上传链路
- 提供 YOLO 推理 API 与 MCP server 供外部工具调用

## 适用场景

- 工地监控摄像头接入后自动识别工人未戴安全帽并告警
- 用安全锥划定禁入区域并监测越界
- 回看违规事件的记录图片作为安全证据

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Construction Hazard Detection** analyses live construction-site video with YOLO. Site teams can watch annotated fe
> L17: Rules can flag missing hard hats and safety vests, workers entering restricted areas, workers near machinery or veh

## 星数曲线

```mermaid
xychart-beta
    title "yihong1120/Construction-Hazard-Detection 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 350 --> 361
    line [353, 352, 351, 352, 353, 354, 355, 357, 359, 360, 360]
```

2026-11-27 353 → 2026-12-26 360（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ef562fc92aed` · [字段定义](../../DATASET.md)*
