# Saramanda9988/LunaBox

⭐ 419 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Saramanda9988/LunaBox) · [官网](https://box.lunarain.top) · 个人维护 · 中文 README

**给 galgame 玩家的视觉小说库管理与游玩统计工具**

基于 Go 的视觉小说（galgame）库管理桌面工具，覆盖 Windows/macOS/Linux，UI 由自研 MyGo 框架原生绘制（v2.0.0 起从 Wails v3+React 迁移）。提供自定义分类、启动游戏时自动记录游玩时长、按日/周/月/年维度的统计与可导出统计海报；支持从 Playnite、PotatoVN、Vnite、Steam 等导入数据，本地备份与 S3/OneDrive/WebDAV 多端同步（beta），提供 CLI 模式管理/启动/备份游戏。AI 部分为可选功能：分析游玩数据生成报告，并将数据通过 MCP 与 CLI skill 暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动游戏自动追踪游玩时长，按日/周/月/年统计并可导出统计海报
- 从 Playnite、PotatoVN、Vnite、ReinaManager、Steam 等导入数据
- 本地备份与 S3/OneDrive/WebDAV/Umbra 多端云同步（beta）
- AI 数据分析报告生成，支持 MCP 暴露与 CLI skill

## 适用场景

- 统一管理我的 galgame 库并自动记录游玩时长
- 生成可分享的年度/月度游玩统计海报
- 多台设备间同步游戏库数据与备份
- 让 AI 基于游玩数据生成趣味报告

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: - **Native rendering** - The UI is drawn natively by MyGo, lightweight and smooth, on Windows, macOS, and Linux
> L20: - **Game categories and playtime tracking** - Organize your library with custom categories and automatically track 
> L22: - **AI insights** - Analyze gameplay data to generate personalized, playful reports, with MCP exposure and CLI skil

## 星数曲线

```mermaid
xychart-beta
    title "Saramanda9988/LunaBox 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 401 --> 420
    line [402, 403, 406, 405, 407, 408, 409, 410, 411, 412, 413, 414, 416, 417, 418, 419, 419]
```

2026-11-29 402 → 2026-12-28 419（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `78c56995ed39` · [字段定义](../../DATASET.md)*
