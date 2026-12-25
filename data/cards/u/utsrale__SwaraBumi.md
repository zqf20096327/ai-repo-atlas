# utsrale/SwaraBumi

⭐ 4 · JavaScript · 推送 2026-12-23 · [GitHub](https://github.com/utsrale/SwaraBumi) · [官网](https://swarabumi.web.id) · 个人维护

**印尼地质灾害开放地理情报平台，含本地 ML 风险评分**

面向印尼居民与分析师/研究者的双模式地理灾害平台：居民模式提供火山、地震、海啸、地面运动四类灾害的汇总信息、官方 KRB WMS 地图与防灾指南；分析模式提供空间统计（Moran's I、LISA、Gutenberg-Richter b-value、EWMA/CUSUM）与完全本地运行的 scikit-learn ML 模块（Isolation Forest 异常检测、0-100 可解释风险评分）。声明输出为指示性，非官方预警渠道。后端 FastAPI，前端 React。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 居民与分析双模式，聚合 BMKG/USGS/PVMBG/Open-Meteo 开放数据
- 空间分析：Moran's I、LISA hotspot、b-value、EWMA/CUSUM
- 100% 本地 AI/ML：Isolation Forest 异常检测与可解释风险评分，无外部 API 费用
- 一键导出 GeoJSON/CSV/Markdown 报告

## 适用场景

- 按所在位置查看四类地质灾害信息与官方危险区地图
- 对地震活动做空间聚类与异常检测分析
- 导出带 AI 评分的数据到 QGIS/ArcGIS 进一步处理

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L38: - **100% Local AI/ML (`scikit-learn`):** Deteksi anomali multivariat **Isolation Forest**, **Explainable Multi-Haza
> L26: - **Untuk Warga:** Informasi 4 bahaya geologi (Gunung Api, Gempa Bumi, Tsunami, Gerakan Tanah) yang ringkas, berbas
> L37: - **Spatial Analytics:** Validasi QC GIS (`EPSG:4326`), matriks bobot spasial $W$ (*k*-NN & *Distance Band*), **Glo

## 星数曲线

```mermaid
xychart-beta
    title "utsrale/SwaraBumi 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b32ef8ceb824` · [字段定义](../../DATASET.md)*
