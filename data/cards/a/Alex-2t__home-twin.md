# Alex-2t/home-twin

⭐ 48 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**Home Assistant 的实时 3D 户型图集成，无需建模与 YAML**

面向 Home Assistant 用户的 HACS 集成：在户型照片上描画房间、墙、门窗生成 3D 平面图，灯光、门帘、空调与传感器按实际位置实时呈现；点击房间可在 3D 视图中控制设备、查看温湿度与 CO2 读数，支持多层楼、家具目录与日夜光照。提供内置编辑器与仪表盘卡片，数据存储于 Home Assistant 的 .storage 并随备份保留，亦可上传照片由其服务器 AI 自动生成户型（照片上传至其服务器处理）。编辑器限管理员使用。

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

- 照片描画或 AI 读图生成 3D 户型（AI 构建免费一次，视频漫步配家具为付费包）
- 3D 视图中按房间控制灯光、门帘与空调，实时显示温湿度与 CO2
- 数据本地保存在 Home Assistant .storage，无需账号
- 多语言界面含中文，旧平板上 3D 画质自动降档

## 适用场景

- 给家庭 Home Assistant 仪表盘加一张可交互的 3D 户型图
- 不想用 Blender/Sweet Home 3D 建模就可视化家里设备位置
- 按房间逐个控制灯光与空调的场景面板

## 场景标签

 · 领域:智能家居/可视化

## 证据(README 行号)

> L4: Draw it over a photo of your plan, or let AI read the photo, and every light, door, curtain and sensor shows up wher
> L33: - **Runs locally**: the plan lives in Home Assistant and in its backups. No account needed, and the plan goes to ou
> L80: Upload a photo of your floor plan, and the walls, rooms, doors and windows are drawn for you, **free**. Add one vid

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 50
    line [27, 33, 40, 41, 43, 44, 47, 48]
```

2026-12-17 27 → 2026-12-24 48（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a216296116aa` · [字段定义](../../DATASET.md)*
