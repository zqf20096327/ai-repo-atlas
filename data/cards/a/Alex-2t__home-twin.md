# Alex-2t/home-twin

⭐ 56 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**为 Home Assistant 生成可交互的实时 3D 户型图，设备状态映射其中**

面向 Home Assistant 用户的 3D 户型图集成：在户型照片上描摹房间，或上传照片由其服务器端 AI 识别生成墙体、门窗与家具，灯光、门、窗帘、温控和传感器按实际位置呈现在 3D 场景中并可点选控制。图纸存于 Home Assistant 的 .storage 并随备份保留，仪表盘与卡片不与开发者服务器通信，仅编辑器面板和 AI 构建时上传数据。提供 HACS 与手动两种安装方式，目前为 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持拍照描摹或 AI 识别户型照片自动生成 3D 图纸（每账户免费一次）
- 带传感器的灯、门、窗帘在 3D 中随实际设备状态开合变化
- 点选房间进入并控制其灯光、窗帘与温控，支持多层、楼梯、庭院与屋顶
- 运行要求仅 Home Assistant 2024.7+ 和支持 WebGL 的浏览器，无需 Blender 或 YAML

## 适用场景

- 把家里的灯光、门窗、温控状态在 3D 户型图中可视化查看
- 在 3D 场景里直接点选灯具和房间进行控制
- 在墙挂平板上展示家庭数字孪生面板

## 场景标签

 · 领域:智能家居/家庭自动化可视化

## 证据(README 行号)

> L3:  A live 3D floor plan of your home, right inside Home Assistant.
> L46: - Trace rooms, walls, doors and windows over a photo of your floor plan, or let AI read the photo for free.
> L77: Upload a photo of your floor plan, and the walls, rooms, doors and windows are drawn for you, **free** once per acc

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 25 --> 58
    line [27, 33, 40, 41, 43, 44, 47, 48, 49, 50, 51, 56]
```

2026-12-17 27 → 2026-12-28 56（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0d0a23d56634` · [字段定义](../../DATASET.md)*
