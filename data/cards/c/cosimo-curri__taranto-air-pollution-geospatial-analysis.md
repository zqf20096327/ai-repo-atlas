# cosimo-curri/taranto-air-pollution-geospatial-analysis

⭐ 6 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/cosimo-curri/taranto-air-pollution-geospatial-analysis) · 组织维护

**塔兰托大气污染地理空间分析研究项目（Sentinel-5P 数据）**

意大利巴里理工大学计算机视觉课程（图像处理模块）的学术项目，分析塔兰托省大气污染物分布：通过 Google Earth Engine 导出 Sentinel-5P 的 NO₂/SO₂/CO/CH₄ 栅格，ArcGIS Pro 经验贝叶斯克里金插值，并以 Random Forest 回归与 PCA 变体做对比实验。仓库保留 116 个 GeoTIFF 成果、ARPA 监测站数据及 117 页学术报告，Python 流水线可复现评估指标。README 明确声明这是研究性工作流，非实时空气质量监测服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 归档 116 个 GeoTIFF：56 个原始栅格、56 个插值栅格、4 个年度差值栅格
- Random Forest 与基于 PCA 的两种协变量方案对比（1,165 个留出像素，R²/RMSE）
- 查看归档栅格与报告无需配置 Earth Engine 或 ArcGIS Pro 账户
- 覆盖 NO₂、SO₂、CO、CH₄ 四种污染物的 2020/2023 年度与月度产品

## 适用场景

- 复现或学习卫星遥感污染制图的研究流程
- 查看塔兰托地区 2020 与 2023 年污染物插值地图
- 参考 Random Forest 空间协变量回归的实验设计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Academic image-processing project examining atmospheric-pollutant patterns in the province of Taranto, Italy. The st
> L5: Developed at **Politecnico di Bari** as part of the **Master's Degree in Computer Engineering**, **Artificial Intell
> L15: These are research workflows and exploratory analyses, **not a live air-quality monitoring service** or a source-ap

## 星数曲线

```mermaid
xychart-beta
    title "cosimo-curri/taranto-air-pollution-geospatial-analysis 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-08 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `8bde7a952a47` · [字段定义](../../DATASET.md)*
