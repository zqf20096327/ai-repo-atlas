# Nasef2017/Bathymetrix-AI

⭐ 26 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Nasef2017/Bathymetrix-AI) · 个人维护

**面向科研人员的 QGIS 卫星测深工具包**

开源 QGIS 工具包，用于卫星衍生测深（SDB）与海岸动力分析。将多光谱卫星影像与 ICESat-2（ATL24）测深数据或其他参考水深结合，在光学浅水区估算水深，覆盖从数据获取到独立验证的完整流程。提供引导式 Studio 八步工作流与 15 个公开处理工具的 Toolbox 两条路径；内置五个处理阶段（预处理、RANSAC 过滤、Auto-ML 建模、空间精化、科学验证），输出 GeoTIFF 深度图、误差图与验证报告。要求 QGIS 4.x（Qt6）及其自带 Python 3.12，通过 ZIP 安装插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条 SDB 主流程：单景、多景（SpatioSpectral）、多年（Spatiotemporal）
- 五个科学处理阶段，含 Auto-ML 回归模型对比与空间交叉验证
- Studio 支持暂停/恢复/取消及断点续算
- 多语言界面（含中文），内置依赖管理器检测缺失库

## 适用场景

- 从 Sentinel-2 与 ICESat-2 数据生成浅海水深图
- 多年期水深变化与海岸侵蚀/淤积趋势分析
- 按 IHO S-44 标准对比测深垂直误差
- 对参考水深点做 RANSAC 去噪与质量控制

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Bathymetrix-AI is an open-source QGIS toolkit for Satellite-Derived Bathymetry (SDB) and coastal dynamics. It combin
> L36: - **Phase 03: Global Auto-ML SDB Modeling:** Compare machine-learning regressors, including Random Forest, boosting

## 星数曲线

```mermaid
xychart-beta
    title "Nasef2017/Bathymetrix-AI 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-03 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e52444e183d9` · [字段定义](../../DATASET.md)*
