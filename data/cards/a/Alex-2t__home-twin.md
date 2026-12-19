# Alex-2t/home-twin

⭐ 40 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**为 Home Assistant 生成实时 3D 户型平面图与可视化控制面板**

作为 Home Assistant 集成（HACS 自定义仓库）运行的 3D 户型图插件：在户型照片上描画房间、墙、门窗，或上传照片由 AI 自动生成平面；灯、门帘、温控与传感器映射到 3D 位置，面板支持按房间点击控制与全屋场景。支持多层楼、家具目录、日夜光照、四级画质自适应，需 Home Assistant 2024.7+ 与支持 WebGL 的浏览器；编辑需管理员权限，平面数据存于本地 .storage，仅 AI 构建功能需上传照片到其服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在户型照片上描画或由 AI 读照片生成平面（含视频走房自动布置家具）
- 灯、门窗、温控、湿度、CO₂ 等设备实时映射到 3D 位置并可控
- HACS/Marketplace/手动 zip 三种安装方式，支持中文等 10 种语言
- 本地运行：平面存于 Home Assistant 及其备份，无账号无云（AI 构建除外）

## 适用场景

- 在 Home Assistant 仪表盘中以 3D 户型图查看和控制全屋设备
- 把现有 HA 区域与设备布置到可视化的家中
- 在旧平板上以自适应画质常驻显示家庭状态面板

## 场景标签

 · 领域:智能家居/可视化

## 证据(README 行号)

> L3:  A live 3D floor plan of your home, right inside Home Assistant.
> L30: - **A plan in minutes**: trace rooms, walls, doors and windows over a photo of your floor plan, or let AI read the 
> L33: - **Runs locally**: the plan lives in Home Assistant and in its backups. No account and no cloud, unless you choose

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 26 --> 41
    line [27, 33, 40]
```

2026-12-17 27 → 2026-12-19 40（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fb0fd533a81d` · [字段定义](../../DATASET.md)*
