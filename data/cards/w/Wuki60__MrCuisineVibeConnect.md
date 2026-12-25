# Wuki60/MrCuisineVibeConnect

⭐ 140 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 个人维护

**为 Lidl Monsieur Cuisine 烹饪机器人提供替代界面与多源食谱**

Toque 是运行在 Monsieur Cuisine Connect/Smart 机器人自身平板上的替代界面（Android APK），读取官方 Lidl 食谱、社区站 toqueapp.org 食谱以及用户自托管的 Mealie/Tandoor 服务器食谱，支持引导式烹饪与按机器人档案区分的多机管理。配套 Android 手机应用经家庭 Wi-Fi 直连控制（含安全限制），另有 Home Assistant 只读集成。安装通过 AI agent 驱动的脚本完成 root/备份/刷入，需 1–2 小时；Smart 机型处于测试阶段，官方声明与 Lidl 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Lidl 官方食谱 API、toqueapp.org 社区食谱与 Mealie/Tandoor 自托管食谱
- AI agent 引导安装：AGENTS.md 配合 PowerShell/Shell 脚本完成备份、root、刷机与安装
- Toque Compagnon 手机应用经局域网配对，支持只读模式与安全限制命令
- 支持 9 种界面语言，适配 7 英寸屏与旋钮、Android 6 / 1 GB RAM 设备

## 适用场景

- 替换烹饪机器人的原厂界面，继续使用官方 Lidl 食谱
- 把自托管 Mealie/Tandoor 食谱同步到机器人上引导烹饪
- 用手机在厨房实时跟进度并有限控制机器人
- 让 AI agent 代为完成机器人的刷机安装流程

## 场景标签

 · 领域:智能家居/烹饪设备工具

## 证据(README 行号)

> L6: the **Connect**, and the **Smart** in test. It runs on the robot's own tablet instead of the stock app
> L97: The easiest way: let an AI agent that can operate your Windows PC or Mac (Claude, ChatGPT,
> L150: - **Dark night-blue interface** designed for the robot's 7" screen and rotary knob, and smooth on its

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 77 --> 145
    line [82, 84, 89, 94, 98, 103, 107, 111, 113, 114, 115, 116, 118, 119, 120, 123, 124, 127, 129, 135, 138, 140, 140]
```

2026-11-26 82 → 2026-12-25 140（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `879c8c7c5324` · [字段定义](../../DATASET.md)*
