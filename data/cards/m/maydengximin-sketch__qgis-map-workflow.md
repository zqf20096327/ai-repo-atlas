# maydengximin-sketch/qgis-map-workflow

⭐ 11 · HTML · MIT · 推送 2026-06-25 · [GitHub](https://github.com/maydengximin-sketch/qgis-map-workflow) · 个人维护 · 中文 README

**用 AI 对话把表格数据变成可编辑的出版级 QGIS 地图**

一个 LLM 技能（skill），通过 QGIS MCP 插件驱动 QGIS，在任意 LLM 客户端里根据用户的表格或空间数据制作地图：自动检测 MCP 连接、导入数据、校验坐标、按图型路由表选图型、按可复现的制图标准设定样式，导出前截图自检，交付可编辑的 `.qgz` 工程及打印布局或地图集。覆盖 QGIS 主要图型（矢量符号化、密度热点、插值、地形、流向、时间动画等）。需自行安装 QGIS（推荐 LTR）、QGIS MCP 插件及 uv/uvx；无 MCP 时仅能生成静态预览草图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 QGIS MCP 插件自主驱动 QGIS，交付可编辑的 .qgz 工程
- 图型路由表覆盖 QGIS 主要图型（等值区域图、KDE 热力图、克里金、地图集等）
- 导出前截图自检，每个图型附可复现的设计规范
- 多图任务先提供风格选项再批量产出

## 适用场景

- 把调查/统计表格快速做成出版级专题地图
- 批量生成一组风格统一的多张地图
- 不熟悉 QGIS 操作也能产出可编辑的地图工程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: An LLM **skill** that drives **QGIS** through the **QGIS MCP plugin** to make
> L55: - **QGIS MCP plugin** — install from QGIS Plugin Manager, then `Start Server` (port 9876)

## 星数曲线

```mermaid
xychart-beta
    title "maydengximin-sketch/qgis-map-workflow 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49b5ef756f49` · [字段定义](../../DATASET.md)*
