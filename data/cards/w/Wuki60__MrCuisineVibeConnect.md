# Wuki60/MrCuisineVibeConnect

⭐ 124 · Kotlin · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 组织维护

**给 Lidl Monsieur Cuisine 料理机替换官方界面的第三方系统**

Toque 是运行在 Monsieur Cuisine Connect/Smart 料理机自带平板上的替代界面，替换原厂应用：下载 Lidl 官方食谱、接入社区站 toqueapp.org 与自托管 Mealie 食谱服务器、提供分步引导烹饪与断电续做。配套 Android 手机伴侣应用（仅经家庭 Wi-Fi 通信）和 Home Assistant 集成。安装需 root/刷入 TWRP，提供供 AI 代理执行的 AGENTS.md 与 Windows/macOS/Linux 安装脚本，Smart 机型标注测试中，使用风险自担。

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

- 读取 Lidl 官方食谱（约 1,700 条法语文谱）与 toqueapp.org 社区食谱、Mealie 自托管食谱
- 伴侣应用经家庭 Wi-Fi 实时跟烹饪进度并受限控制，命令经与机身相同的安全检查
- 提供 AGENTS.md 与 setup 脚本，让 Claude/ChatGPT/Copilot 等 AI 代理代为执行刷机安装
- 针对 7 英寸屏与 1 GB RAM 原平板的轻量界面，7 种语言可扩展

## 适用场景

- 给 Monsieur Cuisine Connect 换掉原厂应用并继续用官方食谱
- 从社区站或自己的 Mealie 服务器把食谱推送到料理机
- 用手机在厨房里查看烹饪进度并做有限控制
- 让 AI 代理按文档一步步完成刷机安装

## 场景标签

 · 领域:智能家居/厨房电器

## 证据(README 行号)

> L5: **Toque** is a fast, modern replacement interface for the Lidl **Monsieur Cuisine** kitchen robots:
> L96: The easiest way: let an AI agent that can operate your Windows PC or Mac (Claude, ChatGPT,
> L149: - **Dark night-blue interface** designed for the robot's 7" screen and rotary knob, and smooth on its

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 28 --> 132
    line [36, 56, 58, 60, 63, 65, 72, 82, 84, 89, 94, 98, 103, 107, 111, 113, 114, 115, 116, 118, 119, 120, 123, 124]
```

2026-11-18 36 → 2026-12-17 124（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `022880cb6f57` · [字段定义](../../DATASET.md)*
