# Nanako0129/Syrtis-Windows

⭐ 47 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Nanako0129/Syrtis-Windows) · [官网](https://github.com/Nanako0129/syrtis) · 个人维护 · 中文 README

**监控 AI 编码 Agent 用量的 Windows 托盘工具**

macOS 菜单栏工具 Syrtis（原名 TokenBar）的 Windows 移植版：托盘常驻读取本机各 AI 编码客户端已写入磁盘的登录凭据，解析 token 与配额用量，以八个视图展示概览、配额、模型、月/日/小时统计与 Agent 限额，托盘图标提供七种显示模式，另含 3D 活动图与多设备用量汇总。提供 x64/arm64 安装包与 Scoop 安装；本仓库已并入主仓库，3.0.0 后不再单独发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude、Codex、GitHub Copilot、Cursor、Grok 等 9 个客户端的本地登录凭据统计用量
- 八个视图（Overview/Quota/Models/Monthly/Daily/Hourly/Stats/Agents）与七种托盘图标显示模式
- Rust 解析核心 + WinUI 3 外壳，D3D11 渲染 3D 活动图
- 多设备用量汇总与繁体/简体中文界面

## 适用场景

- 在 Windows 托盘查看各 AI 编码工具的 token 消耗与配额余量
- 统计每月/每日 AI 编码用量与花费
- 在 WSL 中运行 Claude Code 时读取 Linux 侧用量记录

## 场景标签

 · 领域:开发者工具/AI 编码用量监控

## 证据(README 行号)

> L15: Windows port of Syrtis — the
> L81: The app reads quota for the providers below, using credentials already written to disk by a login
> L87: |Claude|OAuth via `CLAUDE_CODE_OAUTH_TOKEN` or the Claude Code login in `~/.claude/.credentials.json`. Claude Deskt

## 星数曲线

```mermaid
xychart-beta
    title "Nanako0129/Syrtis-Windows 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-24"]
    y-axis "stars" 42 --> 48
    line [43, 44, 46, 47, 47]
```

2026-11-25 43 → 2026-12-24 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5dcfcd9119d` · [字段定义](../../DATASET.md)*
