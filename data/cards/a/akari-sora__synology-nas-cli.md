# akari-sora/synology-nas-cli

⭐ 161 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/akari-sora/synology-nas-cli) · [官网](https://gitlab.com/aa22396584/synology-nas-cli) · 个人维护 · 中文 README

**给 Synology NAS 用户的勒索软件审计与修复 CLI/MCP 工具**

零依赖（仅 Python 标准库，3.8+）的 Synology DSM 7 Web API 命令行工具，兼作 stdio MCP server。核心功能是针对 2026 年 10 月 C3RB3R / .L0CK3D 勒索活动的只读审计（nas incident，覆盖 DSM 版本、漏洞包、防火墙、QuickConnect、SMB1、快照计划等约 17 项）与经 dry-run 计划确认后的分步修复（nas incident fix），另有 deep 取证采集、webhook 健康告警、contain/rescue 等事件响应命令。README 提供多语言提示词，供粘贴给 Claude Code、Cursor 等 agent 按 AGENT-RUNBOOK 执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖、仅标准库，可直接在 DSM 本机运行
- 只读审计 17 项（PASS/WARN/FAIL/SKIP）并输出结构化 JSON
- 修复按 dry-run 计划逐项应用并读回验证，含 --rotate-password/--upgrade 可选项
- 同时是 stdio MCP server，可交由 AI agent 按 runbook 执行

## 适用场景

- 检查我的 Synology NAS 是否暴露在 C3RB3R 勒索攻击面
- 让 AI agent 按提示词自动完成审计与修复流程
- 从终端日常管理 DSM 状态、升级与定时健康告警
- 疑似感染后做 --deep 取证与 contain/rescue 响应

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `nas` is a zero-dependency Python CLI (standard library only, Python 3.8+, so it also runs on DSM itself) and stdio
> L21: Paste either prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Grok Bot, or any tool-using AI agent (Gr

## 星数曲线

```mermaid
xychart-beta
    title "akari-sora/synology-nas-cli 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 101 --> 166
    line [106, 107, 108, 151, 155, 156, 159, 160, 161, 161]
```

2026-11-25 106 → 2026-12-24 161（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3d6f238fb662` · [字段定义](../../DATASET.md)*
