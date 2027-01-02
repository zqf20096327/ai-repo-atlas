# nishant203code/TeraAlert---Landslide-Detection-Early-Warning-System

⭐ 17 · Python · 推送 2026-07-20 · [GitHub](https://github.com/nishant203code/TeraAlert---Landslide-Detection-Early-Warning-System) · 个人维护

**基于卫星影像的滑坡检测与早期预警系统**

面向喜马拉雅地区的滑坡早期预警系统：以 H3 六边形网格索引监控区，从 STAC API 检索 Sentinel-2 无云影像，DeepLabV3+（ResNet50 编码器）生成二值滑坡掩膜并按面积划分严重等级；结合 Open-Meteo 天气数据输出 72 小时风险预测，用遗传算法在 OSM 路网中计算避开危险区的安全路线，并按严重度向灾害管理部门发送邮件预警。FastAPI 后端提供 Swagger 文档，支持 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepLabV3+ 从 Sentinel-2 影像生成滑坡掩膜，按面积四级严重度分类
- H3 网格索引 + STAC 检索的密集地理空间检索架构
- Open-Meteo 降雨与土壤湿度驱动的 72 小时风险预测
- 遗传算法安全路线计算，适应每 5 分钟更新的动态危险区

## 适用场景

- 对喜马拉雅监测区做滑坡自动检测与危险区管理
- 结合天气数据做区域滑坡风险预测
- 灾害响应中计算避开滑坡危险区的通行路线
- 按严重度向 DDMA/NDMA/NDRF 自动发送邮件预警

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: **Final Year Project** - Real-time landslide detection and early warning system using satellite imagery and deep lea
> L46: * **End-to-End Deep Learning System** using DeepLabV3+ to detect landslides from Sentinel-2 satellite imagery

## 星数曲线

```mermaid
xychart-beta
    title "nishant203code/TeraAlert---Landslide-Detection-Early-Warning-System 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 18
    line [14, 16, 17, 17]
```

2026-12-17 14 → 2027-01-02 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `85654b88d5dc` · [字段定义](../../DATASET.md)*
