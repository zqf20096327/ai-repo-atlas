# Alex-2t/home-twin

⭐ 51 · TypeScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**Home Assistant 的实时 3D 户型平面插件，可照片描摹或 AI 读图建户**

面向 Home Assistant 用户的 3D 户型图集成：在平面照片上描摹房间、门、窗，或上传照片由其 AI 服务读图自动生成（每账号免费一次，视频走查可付费布置家具），灯光、门帘、温控与传感器按实际位置呈现在 3D 场景中并可点击控制。通过 HACS 或 Marketplace 安装，计划数据存于 Home Assistant 的 .storage 并随备份保留；AI 构建时照片会上传到开发者服务器处理，仪表盘与卡片不与服务器通信。README 标注项目处于 Beta。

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

- 描摹照片或 AI 读图生成 3D 户型，每账号免费一次
- 灯光、门窗、门帘、温控与传感器实时联动 3D 并可点击控制
- 多楼层、楼梯、屋顶、太阳能板、庭院与泳池等场景元素
- 支持 11 种语言，3D 画质按设备性能自动降档

## 适用场景

- 给 Home Assistant 仪表盘加一个可交互的家庭 3D 视图
- 不想建模或写 YAML，从户型照片快速生成 3D 平面
- 在墙挂平板上查看并控制各房间的灯与温控

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  A live 3D floor plan of your home, right inside Home Assistant.
> L45: - Trace rooms, walls, doors and windows over a photo of your floor plan, or let AI read the photo for free.
> L76: Upload a photo of your floor plan, and the walls, rooms, doors and windows are drawn for you, **free** once per acc

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 25 --> 53
    line [27, 33, 40, 41, 43, 44, 47, 48, 49, 50, 51]
```

2026-12-17 27 → 2026-12-27 51（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `061b86f389b2` · [字段定义](../../DATASET.md)*
