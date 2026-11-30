# poweruserz/OpenTokenUsage

⭐ 76 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/poweruserz/OpenTokenUsage) · [官网](https://opentokenusage.app) · 个人维护

**Windows 11 托盘应用：集中查看 AI 编码工具的用量与限额**

常驻 Windows 11 通知区域的用量监视器，读取本机已登录工具的本地登录态与日志，展示 Claude Code、Codex、Cursor、Copilot 等 25 个 AI 编码工具的会话与周限额、重置时间、消耗速度、按项目与模型的花费，并提供阈值提醒、任务栏条、桌面小部件、CSV 导出与本地回环 HTTP API。通过 WinGet 或安装包安装，仅当前用户安装无需管理员权限，数据不离开本机、无遥测。成本明细依赖 ccusage，需 Bun 或 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取各工具本机已有登录态，无需粘贴 API key
- 限额、重置倒计时、消耗速度与今日花费一屏展示
- 插件化 provider 架构，新工具随应用更新加入
- 本地回环 HTTP API（127.0.0.1:6736）供其他应用读取用量

## 适用场景

- 同时使用多个 AI 编码订阅，想在一个面板看清各额度余量
- 按项目/仓库统计每月 token 花费并导出 CSV
- 在额度即将耗尽前收到通知，安排重置节奏

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: A free, open-source Windows&nbsp;11 tray app that tracks your limits and spend
> L74: - **Plugin-based.** Each provider is a small plugin, so adding one is easy. New providers arrive with app updates.
> L131: ## Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "poweruserz/OpenTokenUsage 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 6 --> 82
    line [15, 18, 20, 23, 25, 12, 39, 46, 48, 50, 51, 52, 54, 56, 58, 60, 61, 64, 66, 72, 74, 76, 76]
```

2026-10-28 15 → 2026-11-30 76（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `426ed9a5c32d` · [字段定义](../../DATASET.md)*
