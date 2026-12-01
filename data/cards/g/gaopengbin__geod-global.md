# gaopengbin/geod-global

⭐ 63 · Rust · GPL-3.0 · 推送 2026-11-06 · [GitHub](https://github.com/gaopengbin/geod-global) · [官网](https://geod-global.laogao.xyz) · 个人维护 · 中文 README

**面向 GIS 用户的遥感与地理空间数据聚合下载桌面工具**

Windows 桌面工作区，聚合 17 类共 133 条数据源（含光学/SAR 影像、DEM、土地覆盖、气候海洋、人口、矢量与地图服务），按类型选择数据、区域检索、多选地图预览、下载并管理本地成果，附 SHA-256 校验与溯源信息。用户可手动探索，也可在设置中接入自带模型启用 Agent 模式生成检索与下载任务。本地使用无需注册账号，需 WebView2 运行时；仅支持 Windows x64 与 2D 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 17 类 133 条数据源（110 可用），覆盖 Sentinel、Landsat、DEM、矢量、地图服务
- 区域检索、多选地图预览、持久化下载任务与原始像素/校验和检查
- BYOK Agent：接入自带模型，通过本地工具准备检索与下载任务
- 本地使用无需 Global 账号；安装包提供 SHA256SUMS 校验

## 适用场景

- 批量下载某区域、某日期、特定云量的 Sentinel-2/Landsat 影像
- 为 GIS 工作流获取 GLO-30 等高程数据
- 按数据类型检索土地覆盖、人口、气候海洋等专题产品
- 接入自己的模型让 Agent 准备检索与下载任务

## 场景标签

 · 领域:遥感/GIS 数据工具

## 证据(README 行号)

> L17: Explore manually or connect your own model to prepare searches and download tasks with the Agent.
> L80: - **Bring your own model:** scoped native tools, task review and persistent jobs. Home conversations and Explore si
> L106: general cross-grid processing and non-Windows installers are not included.

## 星数曲线

```mermaid
xychart-beta
    title "gaopengbin/geod-global 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29", "2026-12-01"]
    y-axis "stars" 62 --> 81
    line [72, 73, 75, 76, 77, 68, 79, 80, 63, 63]
```

2026-10-29 72 → 2026-12-01 63（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `163f8017b20a` · [字段定义](../../DATASET.md)*
