# akari-sora/synology-nas-cli

⭐ 106 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/akari-sora/synology-nas-cli) · [官网](https://gitlab.com/aa22396584/synology-nas-cli) · 个人维护 · 中文 README

**给 Synology NAS 管理者的勒索软件审计与修复 CLI + MCP 服务器**

面向 Synology DSM 7 Web API 的零依赖 Python CLI（仅标准库，Python 3.8+）兼 stdio MCP 服务器，提供状态查看、日志、套件、卷、DSM 升级与定时健康告警等功能，核心是针对 C3RB3R / .L0CK3D 勒索软件事件的只读审计（nas incident）与 dry-run 计划、确认后修复流程，覆盖 DSM 补丁、防火墙、QuickConnect、UPnP 端口转发、AutoBlock、SMB1、快照与 IOC 检查。设计为可交由 AI agent 按 AGENT-RUNBOOK 执行，提供多语言提示词。官方仓库托管在 GitLab，本仓库为镜像。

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

- 一条命令只读审计 20+ 项勒索软件相关安全配置（含 CVE-2024-10441 攻击痕迹）
- dry-run 展示 before→after 计划，确认后逐项执行并回读验证、复审
- stdio MCP 服务器形式，可交由 Claude Code/Codex/Cursor 等 agent 执行
- 零依赖：仅 Python 3.8+ 标准库，可直接在 DSM 上运行

## 适用场景

- 检查暴露在公网的 Synology NAS 是否受 C3RB3R/.L0CK3D 事件影响
- 按 runbook 让 AI agent 自动加固防火墙、AutoBlock、快照等设置
- 终端下日常管理 DSM 状态、套件与升级，并推送健康告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `nas` is a zero-dependency Python CLI (standard library only, Python 3.8+, so it also runs on DSM itself) and stdio
> L21: Paste either prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Grok Bot, or any tool-using AI agent (Gr
> L42: 4. **`nas incident`**: Runs `nas incident --json` (and optionally `--probe --scan`) for a read-only audit of DSM ve

## 星数曲线

```mermaid
xychart-beta
    title "akari-sora/synology-nas-cli 星数(近 15 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-29"]
    y-axis "stars" 1 --> 115
    line [10, 26, 43, 100, 99, 100, 101, 102, 103, 104, 103, 104, 105, 106, 106]
```

2026-10-31 10 → 2026-11-29 106（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c74afe9a752e` · [字段定义](../../DATASET.md)*
