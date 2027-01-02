# Alex-2t/home-twin

⭐ 60 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Alex-2t/home-twin) · [官网](https://twin.sync.md) · 个人维护

**为 Home Assistant 提供可交互的实时 3D 户型仪表板**

面向 Home Assistant 用户的开源 3D 户型编辑器与仪表板：在编辑器中手绘/描摹户型照片、添加门窗楼梯并布置家具，房间绑定到 HA areas 后，灯光、门帘、温控、传感器等设备状态实时反映在 3D 模型中，可点击设备控制。计划存储在 HA 的 .storage 并随备份保存，仪表板与卡片完全本地运行，仅编辑器面板按说明的时机联系 Home Twin 服务。安装经 HACS 或 HA Marketplace，需 HA 2024.7+。可选 AI 功能（读取户型照片、照片建模型、视频布置房间）需登录并将上传文件发送至其服务处理，含免费额度与一次性付费包。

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

- 描摹户型照片或手绘户型，房间绑定 HA areas 后设备状态实时映射到 3D
- 点击 3D 中的灯/门/闸门等设备调用 Home Assistant 控件
- 可选 AI：读取户型照片出图、1-6 张照片建 3D 模型、视频走查自动布置房间
- 支持花园地块、屋顶太阳能板、夜间预览与第一人称行走视角

## 适用场景

- 把家里的户型做成 3D 仪表板，在平板上点灯、看门窗状态
- 通过 3D 模型查看各房间温湿度、CO₂ 与空调状态
- 给车道门、窗帘等传感器设备一个直观的可视化联动界面

## 场景标签

 · 领域:智能家居/可视化仪表板

## 证据(README 行号)

> L22: Home Twin is an open-source editor and dashboard for Home Assistant. Draw your floor plan, furnish it and link the 
> L105: You can draw and furnish your whole home by hand. The optional AI tools require a sign-in and send the files you u
> L124: |Drawn for you|Home Twin|Its own AI reads a photo of your floor plan and draws it (free once); a video walk furnis

## 星数曲线

```mermaid
xychart-beta
    title "Alex-2t/home-twin 星数(近 15 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 63
    line [27, 33, 40, 41, 43, 44, 47, 48, 49, 50, 51, 56, 59, 60, 60]
```

2026-12-17 27 → 2027-01-02 60（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fd7fa1966908` · [字段定义](../../DATASET.md)*
