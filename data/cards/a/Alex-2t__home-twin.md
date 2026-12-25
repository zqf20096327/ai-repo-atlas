# Alex-2t/home-twin

⭐ 49 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**给 Home Assistant 用户的家中实时 3D 平面图集成**

Home Assistant 集成，在仪表盘中呈现住宅的实时 3D 平面图：灯光、门、窗帘、温控与传感器按实际位置显示并随实体状态联动，支持逐层查看、点击房间控制、家具摆放与多语言界面。户型可通过在照片上描摹创建，或使用 Build with AI 由服务端读取照片自动绘制（每账户免费一次，家具布置为付费包），无需 Blender 或 YAML。平面数据保存在 Home Assistant 的 .storage 中；仪表盘与卡片不与开发者服务器通信，仅编辑器面板与 AI 构建功能联网。当前为 Beta，要求 Home Assistant 2024.7 及以上与支持 WebGL 的浏览器。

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

- 照片描摹或 AI 读图两种建图方式，AI 建图每账户免费一次
- 灯光/门/窗帘/温控/传感器在 3D 中随实体状态联动并可点击控制
- 通过 HACS 或 Marketplace 安装，平面数据存于 .storage 并随备份保留
- 支持 11 种界面语言，含中文

## 适用场景

- 在 Home Assistant 仪表盘中以 3D 视图查看和控制家中设备
- 把现有户型照片转成可交互的 3D 平面图
- 在墙面平板上按房间查看温度、湿度等实时读数

## 场景标签

 · 领域:智能家居/Home Assistant 集成

## 证据(README 行号)

> L3:  A live 3D floor plan of your home, right inside Home Assistant.
> L43: - Trace rooms, walls, doors and windows over a photo of your floor plan, or let AI read the photo for free.
> L73: Upload a photo of your floor plan, and the walls, rooms, doors and windows are drawn for you, **free** once per acc

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 25 --> 51
    line [27, 33, 40, 41, 43, 44, 47, 48, 49]
```

2026-12-17 27 → 2026-12-25 49（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `30b8c490e9f2` · [字段定义](../../DATASET.md)*
