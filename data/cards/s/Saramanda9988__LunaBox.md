# Saramanda9988/LunaBox

⭐ 417 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Saramanda9988/LunaBox) · [官网](https://box.lunarain.top) · 个人维护 · 中文 README

**面向视觉小说玩家的游戏库管理与游玩统计工具**

基于 Go 与 MyGo 原生渲染的视觉小说（Galgame）管理工具，覆盖 Windows/macOS/Linux。功能包括自定义分类整理游戏库、启动游戏时自动记录会话时长、按日/周/月/年的多维统计并可导出分享海报卡片；支持从 Playnite、PotatoVN、Vnite、Steam 等来源导入数据与文件夹批量导入；提供本地备份与 S3 兼容存储、OneDrive、WebDAV 的云同步，以及管理/启动/备份游戏的 CLI 模式。AI 部分为基于游玩数据生成个性化报告，并通过 MCP 暴露与 CLI 技能支持数据使用场景。安装通过 Releases 下载安装包，数据本地存储。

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

- 启动游戏时自动追踪会话时长，按日/周/月/年统计并可导出海报卡片
- AI 分析游玩数据生成个性化报告，支持 MCP 暴露与 CLI 技能
- 从 Playnite、PotatoVN、Vnite、ReinaManager、Steam 等导入数据
- 本地备份与 S3/OneDrive/WebDAV 多端云同步

## 适用场景

- 整理我的 galgame 游戏库并按自定义分类管理
- 统计我每月玩了哪些视觉小说、时长多少
- 把游玩数据导入并跨设备同步备份
- 用 CLI 命令行管理、启动和备份游戏

## 场景标签

 · 领域:游戏/桌面工具

## 证据(README 行号)

> L17: - **Native rendering** - The UI is drawn natively by MyGo, lightweight and smooth, on Windows, macOS, and Linux
> L18: - **Game categories and playtime tracking** - Organize your library with custom categories and automatically track 
> L20: - **AI insights** - Analyze gameplay data to generate personalized, playful reports, with MCP exposure and CLI skil

## 星数曲线

```mermaid
xychart-beta
    title "Saramanda9988/LunaBox 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 400 --> 418
    line [402, 401, 402, 403, 406, 405, 407, 408, 409, 410, 411, 412, 413, 414, 416, 417, 417]
```

2026-11-25 402 → 2026-12-24 417（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2b5f3e8d5b13` · [字段定义](../../DATASET.md)*
