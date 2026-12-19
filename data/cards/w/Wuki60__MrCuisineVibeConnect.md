# Wuki60/MrCuisineVibeConnect

⭐ 127 · Kotlin · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 个人维护

**为 Lidl Monsieur Cuisine 料理机器人替换原厂界面的开源系统**

Toque 是运行在 Monsieur Cuisine Connect/Smart 机器人自带平板上的替换界面，替代原厂应用：读取 Lidl 官方食谱（来自 monsieur-cuisine.com 公开 API）、toqueapp.org 社区食谱、用户自建的 Mealie/Tandoor 服务器食谱，提供引导烹饪、购物清单、伴侣手机 App、Home Assistant 集成。安装需 root/刷 TWRP，通过脚本 toque-setup.ps1/.sh 完成，可由能在电脑上操作的 AI agent 按 AGENTS.md 引导执行，也提供 Windows/macOS/Linux 手动安装文档。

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

- 支持 Connect（SKMC 1200/1100）与 Smart（SKMS 1200，测试中），适配 1GB RAM/Android 6 原机硬件
- 食谱来源：Lidl 官方 API、toqueapp.org 社区站、Mealie/Tandoor 自托管服务器、JSON 文件导入
- 伴侣 App 经家庭 Wi-Fi 本地通信，支持配对、只读模式与 Home Assistant 集成
- 提供 AI agent 引导安装（AGENTS.md + setup 脚本）及 9 种界面语言

## 适用场景

- 用替换界面解锁 Monsieur Cuisine Connect 的食谱与功能
- 把自托管 Mealie/Tandoor 食谱同步到料理机器人
- 通过手机 App 或 Home Assistant 查看和控制烹饪状态

## 场景标签

 · 领域:智能家居/厨房电器

## 证据(README 行号)

> L5: **Toque** is a fast, modern replacement interface for the Lidl **Monsieur Cuisine** kitchen robots:
> L95: ## Install with an AI agent (Connect)

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 52 --> 133
    line [58, 60, 63, 65, 72, 82, 84, 89, 94, 98, 103, 107, 111, 113, 114, 115, 116, 118, 119, 120, 123, 124, 127, 127]
```

2026-11-20 58 → 2026-12-19 127（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `27f8cad73bf6` · [字段定义](../../DATASET.md)*
