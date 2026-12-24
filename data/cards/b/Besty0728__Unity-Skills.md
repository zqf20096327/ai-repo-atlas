# Besty0728/Unity-Skills

⭐ 2,011 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Besty0728/Unity-Skills) · [官网](https://www.micostar.cc) · 个人维护 · 中文 README

**让 AI 编码助手通过 REST Skills 直接操作 Unity 编辑器的自动化引擎**

基于 REST API 的 Unity 编辑器自动化引擎，通过 Unity 插件内嵌服务器向 AI 终端暴露 71 个 Skills（58 类别、62 源文件）与 39 个顾问设计模块。治理层提供四段防护：执行前 dryRun/plan 预演、基于风险元数据的高危操作门控、JSONL 审计日志、五类持久快照与按任务回滚。权限分 Approval/Auto/Bypass 三档，支持批量事务操作。安装路径为 Unity Package Manager Git URL，面向使用 AI 编码工具的 Unity 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 71 个 REST Skills 覆盖编辑器自动化，附 39 个顾问设计模块
- 三档权限模式（Approval/Auto/Bypass）与每技能风险门控及 Allowlist
- dryRun/plan 预执行预演、JSONL 审计日志与按任务回滚
- 支持 Claude Code/Antigravity/Codex/Cursor/Kimi Code/OpenCode 一键安装

## 适用场景

- 让 Claude Code 等 AI 助手批量操作 Unity 场景与预制体
- 高危操作前预演影响并保留审计与回滚记录
- 同时控制多个 Unity 项目实例

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  REST API-based AI-driven Unity Editor Automation Engine
> L60: - 🤖 **6 Major IDEs Native Support**: Claude Code / Antigravity / Codex / Cursor / OpenCode / Kimi Code — one-click 

## 星数曲线

```mermaid
xychart-beta
    title "Besty0728/Unity-Skills 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1965 --> 2013
    line [1969, 1975, 1976, 1977, 1978, 1980, 1981, 1982, 1981, 1983, 1985, 1987, 1988, 1990, 1995, 1996, 1997, 1999, 2001, 2002, 2005, 2009, 2009]
```

2026-11-25 1,969 → 2026-12-24 2,009（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `83c784ea91d3` · [字段定义](../../DATASET.md)*
