# PranavDarade/Digital-City-Twin

⭐ 3 · Python · 推送 2026-12-02 · [GitHub](https://github.com/PranavDarade/Digital-City-Twin) · 组织维护

**伦敦城市规划假设模拟器：新增道路后预测全路网 NO₂ 变化**

面向伦敦的 what-if 规划工具：将实测交通量按反距离加权分配到 OpenStreetMap 路网，用嵌套留一交叉验证的 Ridge 回归（含 Lasso 特征筛选）从交通与道路特征预测 NO₂ 浓度；新增道路后以蒙特卡洛最短路径采样重新分配交通，输出每个路网节点的 NO₂ 变化。提供两种使用方式：按序执行的 Python 脚本流水线（生成 Folium 地图），以及带登录、角色权限、Leaflet 地图绘制场景、后台模拟任务与 PDF 报告的 FastAPI 平台。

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

- 嵌套留一交叉验证的 Ridge + Lasso 特征筛选管线（LOO-RMSE 4.75 µg/m³，n=77）
- 新增道路后经蒙特卡洛最短路径采样重分配交通并逐节点预测 NO₂
- FastAPI 平台含登录、角色权限、后台模拟任务与 PDF/HTML 报告
- 支持离线底图模式（BASEMAP=none）

## 适用场景

- 评估新建道路对伦敦各路段空气污染的影响
- 对多个规划场景进行对比分析并导出报告
- 复现交通重分配与 NO₂ 预测的完整流水线

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: road network, trains a model that predicts **NO₂** concentrations from traffic and road features,
> L14: - **Web platform:** a FastAPI application with login, role-based access, a Leaflet map for
> L25: 4. **Model:** Ridge regression with in-fold Lasso feature selection. It is evaluated with nested

## 星数曲线

```mermaid
xychart-beta
    title "PranavDarade/Digital-City-Twin 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e536612bcae4` · [字段定义](../../DATASET.md)*
