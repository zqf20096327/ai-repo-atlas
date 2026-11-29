# Wuki60/MrCuisineVibeConnect

⭐ 94 · Kotlin · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 组织维护

**Lidl Monsieur Cuisine 料理机器人的第三方替换界面与应用生态**

Toque 替换 Lidl Monsieur Cuisine Connect/Smart 机器人原厂应用，运行在机器人自带平板上，保留官方 Lidl 菜谱（通过 monsieur-cuisine.com 公共 API 下载），并接入社区站 toqueapp.org、自托管 Mealie 服务器与手机伴侣应用。安装方式包括让可操作电脑的 AI agent 按 AGENTS.md 执行安装脚本（Windows/macOS，含备份、root、TWRP、ADB），也提供手动文档。Smart 型号支持处于测试状态，SKMC 1100 需重建 TWRP。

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

- 通过公共 API 下载约 1,700 条官方 Lidl 菜谱，无需账号与服务器
- AI agent 友好安装：AGENTS.md 加 setup 脚本完成备份/root/刷入
- 社区菜谱站 toqueapp.org 与手机伴侣 App（仅局域网 Wi-Fi 通信）
- 支持接入自托管 Mealie 服务器菜谱，只读同步

## 适用场景

- 替换 Monsieur Cuisine Connect/Smart 的原厂界面
- 在机器人、社区站与自己的 Mealie 服务器间同步菜谱
- 用手机或平板通过 Wi-Fi 跟踪和有限控制烹饪过程
- 让 AI agent 代为执行刷机安装流程

## 场景标签

 · 领域:智能家居/烹饪设备工具

## 证据(README 行号)

> L5: **Toque** is a fast, modern replacement interface for the Lidl **Monsieur Cuisine** kitchen robots:
> L87: ## Install with an AI agent (Connect)
> L89: The easiest way: let an AI agent that can operate your Windows PC or Mac (Claude, ChatGPT,

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 12 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 9 --> 101
    line [16, 36, 56, 58, 60, 63, 65, 72, 82, 84, 89, 94]
```

2026-11-16 16 → 2026-11-29 94（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d20fab7a2c13` · [字段定义](../../DATASET.md)*
