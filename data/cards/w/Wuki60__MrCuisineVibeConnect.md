# Wuki60/MrCuisineVibeConnect

⭐ 161 · Kotlin · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Wuki60/MrCuisineVibeConnect) · [官网](https://toqueapp.org) · 个人维护

**给 Monsieur Cuisine 厨师机的替代界面与配套应用**

Toque 运行在 Lidl Monsieur Cuisine Connect/Smart 厨师机自带平板上，替换原厂应用，读取 Lidl 官方食谱、toqueapp.org 社区食谱及用户自建 Mealie/Tandoor 服务器食谱，提供引导式烹饪与多语言界面。配套 Android 应用 Toque Compagnon 经家庭 Wi-Fi 跟踪烹饪进度并有限控制，支持 Home Assistant 只读集成与 MQTT 状态发布。安装需 root 厨师机：可由 AI 代理按 AGENTS.md 执行 setup 脚本，或按 Windows/macOS/Linux 手动指南操作。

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

- 下载约 1700 份 Lidl 官方食谱（含每步机器参数），无需账号
- 读取用户自建 Mealie/Tandoor 服务器的食谱并解析步骤参数
- 配套手机应用经本地 Wi-Fi 配对，支持只读模式与 Home Assistant/MQTT 集成
- 提供 AGENTS.md 与 setup 脚本，可由 AI 代理自动完成 root 安装流程

## 适用场景

- 替换 Lidl 厨师机原厂界面并继续使用官方食谱
- 把自托管 Mealie/Tandoor 食谱同步到厨师机
- 在手机上跟踪烹饪进度并有限控制厨师机
- 把厨师机状态接入 Home Assistant 家庭自动化

## 场景标签

 · 领域:智能家居/厨房设备

## 证据(README 行号)

> L5: **Toque** is a fast, modern replacement interface for the Lidl **Monsieur Cuisine** kitchen robots:
> L98: ## Install with an AI agent (Connect)
> L119: Allow 1 to 2 hours. Without an agent: docs/INSTALLATION.md (Windows) or

## 星数曲线

```mermaid
xychart-beta
    title "Wuki60/MrCuisineVibeConnect 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 103 --> 155
    line [107, 111, 113, 114, 115, 116, 118, 119, 120, 123, 124, 127, 129, 135, 138, 140, 141, 143, 149, 151, 151]
```

2026-12-03 107 → 2027-01-02 151（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1e3934caba00` · [字段定义](../../DATASET.md)*
