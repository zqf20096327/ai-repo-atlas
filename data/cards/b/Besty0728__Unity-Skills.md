# Besty0728/Unity-Skills

⭐ 2,014 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Besty0728/Unity-Skills) · [官网](https://www.micostar.cc) · 个人维护 · 中文 README

**让 AI 编码工具通过 REST 技能直接控制 Unity 编辑器的自动化引擎**

基于 REST API 的 Unity 编辑器 AI 自动化引擎，提供 71 个 REST Skills 工具集与 39 个设计咨询模块，供 Claude Code、Cursor、Codex 等 AI 编码工具调用以操作场景、预制体与资源。核心机制包括三级权限模式（Approval/Auto/Bypass）、每技能风险元数据门控、JSONL 审计日志、五类持久快照与按任务回滚、dryRun/plan 预演及批量事务。官方维护基线为 Unity 2022.3+。安装提供 npx 一行命令与 Unity Package Manager Git URL 两条路径。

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

- 71 个 REST Skills 工具集，覆盖 58 个类别，支持批量事务操作
- 三级权限模式（Approval/Auto/Bypass）与按技能风险门控
- JSONL 结构化审计日志与五类跨 Domain Reload 持久快照
- 六种 AI 编码工具（Claude Code/Codex/Cursor 等）一键安装支持

## 适用场景

- 用 AI 编码工具批量搭建与修改 Unity 场景和预制体
- 团队在权限审批与审计约束下让 AI 安全操作真实工程
- 用 PlayMode 回归套件与失败截图做视觉验证

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  REST API-based AI-driven Unity Editor Automation Engine
> L58: - 🛠️ **71 REST Skills Toolkit**: 62 source files across 58 categories, plus 39 advisory design modules, with Batch 
> L61: - 🤖 **6 Major IDEs Native Support**: Claude Code / Antigravity / Codex / Cursor / OpenCode / Kimi Code — one-click 

## 星数曲线

```mermaid
xychart-beta
    title "Besty0728/Unity-Skills 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1974 --> 2016
    line [1977, 1978, 1980, 1981, 1982, 1981, 1983, 1985, 1987, 1988, 1990, 1995, 1996, 1997, 1999, 2001, 2002, 2005, 2009, 2011, 2013, 2013]
```

2026-11-28 1,977 → 2026-12-27 2,013（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7274ff9eaec9` · [字段定义](../../DATASET.md)*
