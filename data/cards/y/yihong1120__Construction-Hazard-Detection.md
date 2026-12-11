# yihong1120/Construction-Hazard-Detection

⭐ 351 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/yihong1120/Construction-Hazard-Detection) · [官网](https://visionnaire-cda17.web.app/) · 个人维护 · 中文 README

**工地视频安全隐患检测：识别未戴安全帽/背心及危险接近**

用 YOLO 分析工地实时视频的系统：检测未戴安全帽、未穿安全背心、进入限制区、靠近机械或车辆等违规行为；用 HDBSCAN 对安全锥坐标聚类生成监控区域，后处理算法提升检测精度。站点团队可查看标注画面、回看事件图像并接收告警。提供 Python 摄像头服务（依赖 PostgreSQL、Redis、MediaMTX）与独立 Rust 管线（TensorRT/CUDA/OpenCV）两种运行时，覆盖数据训练、Flutter/Web 客户端及 MCP 推理接口。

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

- YOLO 检测安全帽/背心缺失与机械车辆接近等隐患
- HDBSCAN 聚类安全锥坐标生成监控区域
- Python 与 Rust（TensorRT/CUDA）双运行时管线
- 告警与画面标注支持中/英/法/泰/越/印尼/日多语言

## 适用场景

- 工地摄像头实时监测工人安全装备佩戴情况
- 对靠近机械或进入限制区的工人自动告警
- 回看违规事件图像并存档证据记录

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Construction Hazard Detection** analyses live construction-site video with YOLO. Site teams can watch annotated fe
> L11: ## What It Detects
> L76: |Call the detector from another tool|YOLO inference API · Model Context Protocol (MCP) server|

## 星数曲线

```mermaid
xychart-beta
    title "yihong1120/Construction-Hazard-Detection 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-11"]
    y-axis "stars" 350 --> 355
    line [352, 353, 354, 352, 353, 352, 351, 351]
```

2026-11-12 352 → 2026-12-11 351（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d30dfeb040f0` · [字段定义](../../DATASET.md)*
