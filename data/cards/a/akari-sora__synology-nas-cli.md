# akari-sora/synology-nas-cli

⭐ 162 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/akari-sora/synology-nas-cli) · [官网](https://gitlab.com/aa22396584/synology-nas-cli) · 个人维护

**面向 Synology DSM 管理员的勒索软件审计修复 CLI + MCP 服务器**

零依赖（仅 Python 标准库，3.8+）的 Synology DSM 7 Web API 命令行工具，同时是 stdio MCP 服务器。核心功能为一条命令审计 NAS 是否暴露于 2026 年 10 月的 C3RB3R / .L0CK3D 勒索软件攻击面（检查 DSM 版本、漏洞包、防火墙、QuickConnect、UPnP、SMB1、admin 账户、快照计划、IOC 痕迹等约 15 项），第二条命令按 dry-run 计划修复并回读验证。设计为可直接交给 AI agent 执行（提供多语言提示词与 AGENT-RUNBOOK），也可在终端独立使用。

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

- 一条命令只读审计（PASS/WARN/FAIL/SKIP + JSON schema 输出），一条命令 dry-run→修复→回读验证
- 零依赖：仅 Python 3.8+ 标准库，可直接在 DSM 本机运行
- stdio MCP 服务器 + 提供面向 Claude Code/Codex/Cursor 等的现成提示词与 agent runbook
- 支持 TLS 指纹固定、2FA 可信设备令牌、深度 root 采集器与 webhook 健康告警

## 适用场景

- 检查暴露公网的 Synology NAS 是否存在 C3RB3R 勒索软件可利用的配置
- 让 AI agent 按 runbook 自动完成审计、计划确认与修复流程
- 从终端日常管理 DSM 状态、包、卷、升级与定时健康告警
- 勒索事件后的 IOC 深度排查（日志、crontab、/bin、账户、SSH keys）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: `nas` is a zero-dependency Python CLI (standard library only, Python 3.8+, so it also runs on DSM itself) and stdio
> L19: ## Hand it to your agent

## 星数曲线

```mermaid
xychart-beta
    title "akari-sora/synology-nas-cli 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 101 --> 167
    line [106, 107, 108, 151, 155, 156, 159, 160, 161, 162, 162]
```

2026-12-03 106 → 2027-01-02 162（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1b9d978ec884` · [字段定义](../../DATASET.md)*
