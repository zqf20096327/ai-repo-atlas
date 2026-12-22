# Alex-2t/home-twin

⭐ 44 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**为 Home Assistant 生成实时 3D 户型图的可视化面板**

Home Assistant 集成：在照片底图上描画房间、墙、门、窗生成 3D 户型，或上传户型照片由其 AI 服务读取自动绘制（免费一次，家具布置为付费包）；灯光、窗帘、温控与传感器按位置实时呈现，点选房间即可控制，支持多楼层、家具目录、昼夜光照、10 种语言。计划数据存于 Home Assistant `.storage` 并随备份保存；编辑器限管理员使用，Beta 阶段。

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

- 照片描画或 AI 读取户型图两种建图方式（AI 构建免费一次）
- 3D 面板实时呈现灯光、门窗开合、温湿度与 CO₂，点选房间控制
- 面板与卡片两种呈现，4 档画质在低端设备自动降级
- 计划本地存储于 Home Assistant，支持多楼层与家具目录

## 适用场景

- 在 Home Assistant 仪表盘里按真实位置查看和控制家中设备
- 不用 Blender 建模即可得到可交互的 3D 户型
- 向家人展示每个房间的实时灯光、温湿度状态

## 场景标签

 · 领域:智能家居/可视化

## 证据(README 行号)

> L3:  A live 3D floor plan of your home, right inside Home Assistant.
> L30: - **A plan in minutes**: trace rooms, walls, doors and windows over a photo of your floor plan, or let AI read the 
> L33: - **Runs locally**: the plan lives in Home Assistant and in its backups. No account needed, and the plan goes to ou

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 26 --> 45
    line [27, 33, 40, 41, 43, 44]
```

2026-12-17 27 → 2026-12-22 44（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `39a0264751a4` · [字段定义](../../DATASET.md)*
