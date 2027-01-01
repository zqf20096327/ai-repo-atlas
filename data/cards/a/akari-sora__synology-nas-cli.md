# akari-sora/synology-nas-cli

⭐ 162 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/akari-sora/synology-nas-cli) · [官网](https://gitlab.com/aa22396584/synology-nas-cli) · 个人维护 · 中文 README

**面向 AI agent 的 Synology DSM 7 审计修复 CLI 与 MCP 服务器**

零依赖（仅标准库）的 Python CLI 与 stdio MCP 服务器，封装 Synology DSM 7 Web API：状态/健康/日志/套件/卷/Tailscale/升级查询、webhook 定时健康告警，以及针对 C3RB3R/.L0CK3D 勒索攻击活动的检查与修复。incident 命令只读审计 20 余项（DSM 公告补丁、防火墙、QuickConnect、UPnP、AutoBlock、SMB1、admin 账户、快照调度、WORM 锁、勒索痕迹、CVE-2024-10441 尝试），经 dry-run 计划确认后按序应用并回读验证。README 提供提示词模板与 AGENT-RUNBOOK.md 供 Claude Code、Codex、Cursor 等 agent 驱动执行。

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

- 一条命令只读审计、一条命令 dry-run 计划后应用修复并回读验证
- 仅 Python 标准库（3.8+），可直接在 DSM 本体运行
- stdio MCP 服务器形式，可被工具型 AI agent 调用
- 支持 --deep root 级只读采集与 --ransom-scan 文件扫描

## 适用场景

- 排查 Synology NAS 是否暴露于 C3RB3R/.L0CK3D 勒索攻击面并加固
- 把 NAS 审计与修复流程交给 AI agent 按 runbook 执行
- 从终端持续管理 DSM 状态并接收 webhook 健康告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `nas` is a zero-dependency Python CLI (standard library only, Python 3.8+, so it also runs on DSM itself) and stdio
> L21: Paste either prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Grok Bot, or any tool-using AI agent (Gr

## 星数曲线

```mermaid
xychart-beta
    title "akari-sora/synology-nas-cli 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 101 --> 167
    line [106, 107, 108, 151, 155, 156, 159, 160, 161, 162, 162]
```

2026-12-02 106 → 2027-01-01 162（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15a07b56a1c5` · [字段定义](../../DATASET.md)*
