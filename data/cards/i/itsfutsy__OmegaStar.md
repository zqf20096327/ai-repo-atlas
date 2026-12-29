# itsfutsy/OmegaStar

⭐ 24 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/itsfutsy/OmegaStar) · [官网](https://abramindustries.com/#omega-star) · 个人维护

**把 Claude Code 变成可排班 AI 员工团队的桌面应用**

开源桌面应用（Rust + Tauri 2 + React），将已安装的 Claude Code（或 Codex CLI）作为底层运行时，以 `claude -p` 在后台运行多个 AI 员工。用户像带新人一样教学，员工自行撰写 Agent Skills 格式的技能文件夹、设置定时任务、互相交接工作，问题与决策汇入统一收件箱；提供 Mac/Windows/Linux 安装包，需先登录 Claude Code，另有付费订阅的手机配对应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 员工在工作中自行编写、整理可撤销的技能文件（Agent Skills 格式，可迁移到其他编码 agent）
- 员工自设定时任务，无需用户写 cron
- 底层复用 Claude Code 的模型、命令行工具与用户级 MCP 服务器，可扩展 Chrome 控制
- Supervised/Autonomous 两级权限，支持手机 App 远程审批

## 适用场景

- 让 AI 员工按计划独立处理退款、客服等重复性业务
- 通过教学对话沉淀可复用的 agent 技能库
- 手机上查看任务进度并远程批准决策

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L43: **Under the hood,** every employee is Claude Code itself, running in the background under your login with `claude -
> L35: Skills are small and composable, so one lesson improves every job that uses that skill without you having to write 

## 星数曲线

```mermaid
xychart-beta
    title "itsfutsy/OmegaStar 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-30 21 → 2026-12-29 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7db86942897d` · [字段定义](../../DATASET.md)*
