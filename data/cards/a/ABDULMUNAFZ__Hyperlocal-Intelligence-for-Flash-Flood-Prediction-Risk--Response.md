# ABDULMUNAFZ/Hyperlocal-Intelligence-for-Flash-Flood-Prediction-Risk--Response

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-11-03 · [GitHub](https://github.com/ABDULMUNAFZ/Hyperlocal-Intelligence-for-Flash-Flood-Prediction-Risk--Response) · [官网](https://www.techmavericks.me/) · 组织维护

**面向山区的 30 米级山洪预警与救援协同系统**

为印度 Smart India Hackathon 2026（NDRF 问题 26192）构建的系统：以 Copernicus 30 m DEM、Open-Meteo 雨情、HRSL 人口等多源数据驱动，提供 ML 风险预测（17 特征 Random Forest+XGBoost+logistic 集成）、SCS-CN 产流与二维浅水物理模拟、滑坡模型、PostGIS 地理围栏推送警报、市民 PWA 求救与 OSRM 疏散路线、救援指挥台。以 FastAPI+React 全栈交付，Docker Compose 一键起 postgres/postgis、redis、backend、celery、frontend、nginx。标注模型输出未经实地验证，救援账号须管理员开通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 特征 ML 集成输出逐点风险百分比与主要驱动因素，标注 unvalidated
- SCS-CN 产流→2D 浅水演算→滑坡组合的逐小时物理模拟
- PostGIS 地理围栏 Web Push：仅向危险区内人员推送
- 市民 PWA：GPS 求救、人数申报、最近安全点与步行路线、200 m 内验证到达

## 适用场景

- 山区街区级山洪风险预测与预警推送
- 灾害响应方在 3D 指挥台上分配救援与划定安全点
- 规划分析人员跑降雨情景模拟看暴露人口与断路
- 市民在手机上安装 PWA 接收警报并发起求救

## 场景标签

 · 领域:灾害管理/应急响应

## 证据(README 行号)

> L78: |🤖|**ML flash-flood risk**|17-feature ensemble (Random Forest + XGBoost + logistic) with top drivers per location —
> L79: |🌊|**Physics simulation**|SCS-CN runoff → 2-D shallow-water routing (LISFLOOD-FP style) → flood depth / velocity / 
> L226: docker compose up -d          # postgres+postgis, redis, backend, celery worker & beat, frontend, nginx

## 星数曲线

```mermaid
xychart-beta
    title "ABDULMUNAFZ/Hyperlocal-Intelligence-for-Flash-Flood-Prediction-Risk--Response 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-21"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 23, 23]
```

2026-11-22 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `07cdfe344e77` · [字段定义](../../DATASET.md)*
