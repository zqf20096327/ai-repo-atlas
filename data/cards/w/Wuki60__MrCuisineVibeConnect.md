# Wuki60/MrCuisineVibeConnect

⭐ 114 · Kotlin · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 个人维护

**给 Lidl Monsieur Cuisine 料理机器人换装的开源界面**

替换 Monsieur Cuisine Connect/Smart 机器人原厂应用的自定义界面，运行在机器人自带平板上，保留官方 Lidl 菜谱下载，并接入社区站点 toqueapp.org、自建 Mealie 服务器菜谱，提供分步引导烹饪、内置称重、断电续做、购物清单与手机伴侣应用（局域 Wi-Fi 配对）及 Home Assistant 集成。安装需 root/TWRP 刷入流程，README 提供 Windows/macOS/Linux 安装脚本，并支持让 Claude/ChatGPT 等 AI agent 按 AGENTS.md 代为执行安装。Smart 机型处于测试阶段，部分硬件版本尚不支持。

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

- 运行于机器人自带平板，替换原厂应用，保留官方菜谱（每晚或按需从 monsieur-cuisine.com 公共 API 下载）
- 支持 toqueapp.org 社区菜谱与自建 Mealie 服务器菜谱接入，无需账号即可拉取社区菜谱
- Android 伴侣应用通过家庭 Wi-Fi 局域网配对控制，命令经与机器人本机相同的安全检查
- 提供 AI agent 驱动的安装流程（AGENTS.md + setup 脚本），覆盖备份、root、刷入步骤

## 适用场景

- 给 Monsieur Cuisine Connect 机器人安装社区自制界面并使用官方菜谱
- 把自建 Mealie 服务器里的菜谱同步到料理机器人
- 通过手机或 Home Assistant 在局域网内查看和控制烹饪状态
- 让 AI agent 代为执行机器人的刷机安装流程

## 场景标签

 · 领域:智能家居/厨房电器

## 证据(README 行号)

> L5: **Toque** is a fast, modern replacement interface for the Lidl **Monsieur Cuisine** kitchen robots:
> L94: ## Install with an AI agent (Connect)
> L157: - **Lidl recipes, straight from monsieur-cuisine.com.** Toque downloads the official Monsieur

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 18 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 7 --> 123
    line [16, 36, 56, 58, 60, 63, 65, 72, 82, 84, 89, 94, 98, 103, 107, 111, 113, 114]
```

2026-11-16 16 → 2026-12-07 114（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0e05efc0fd00` · [字段定义](../../DATASET.md)*
