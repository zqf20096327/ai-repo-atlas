# poweruserz/OpenTokenUsage

⭐ 101 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/poweruserz/OpenTokenUsage) · [官网](https://opentokenusage.app) · 个人维护

**在 Windows 11 任务栏显示 AI 编码工具用量与限额的托盘应用**

运行在 Windows 11 通知区的托盘应用，读取本机各 AI 编码工具已有的登录状态获取用量数据，无需粘贴 API key。提供会话与周限额、重置倒计时、消耗速度、项目级成本统计与用量提醒；支持托盘图标、任务栏条、桌面小组件与屏幕边缘栏多种展示形式，并通过本地插件机制接入各提供方。数据仅保存在本机，无遥测，提供本地回环 HTTP API。安装用 WinGet 或安装包，每用户安装无需管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本机已有登录状态，无需粘贴 API key
- 托盘/任务栏/桌面小组件/屏幕边缘栏多种用量展示
- 项目级成本统计、CSV 导出与 13 种货币换算
- 插件式提供方架构与 127.0.0.1:6736 本地 HTTP API

## 适用场景

- 同时使用 Claude Code、Codex、Cursor 等多个 AI 编码工具时统一查看限额
- 在限额耗尽前收到提醒并查看消耗速度
- 按 git 仓库与分支统计 AI 用量成本
- 本地应用通过 HTTP API 读取用量数据

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: A free, open-source Windows&nbsp;11 tray app that tracks your limits and spend
> L74: - **Plugin-based.** Each provider is a small plugin, so adding one is easy. New providers arrive with app updates.

## 星数曲线

```mermaid
xychart-beta
    title "poweruserz/OpenTokenUsage 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 61 --> 104
    line [64, 66, 72, 74, 76, 78, 80, 81, 82, 83, 84, 87, 90, 94, 95, 96, 98, 100, 101, 101]
```

2026-11-25 64 → 2026-12-24 101（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6471e80d444c` · [字段定义](../../DATASET.md)*
