# williamjinq/cetus

⭐ 154 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/williamjinq/cetus) · [官网](https://cetus.run) · 个人维护 · 中文 README

**macOS 桌面客户端：统一管理多种编码 agent 并长期推进目标**

开源 Mac 桌面应用，围绕「递归自我改进（RSI）」组织 agent 工作：用户交给一个目标，agent 按计划周期性运行、每周评审自身方法并可试运行/回退规则，重要决策由用户审批。应用同时充当多运行时的统一界面，把 Claude Code、Codex 等已安装的 CLI 接入同一窗口，提供审批收件箱、定时任务、快捷启动器与 iPhone 远程审批。需先安装并登录至少一个 agent CLI；RSI 项目处于 beta，要求 Apple Silicon 与 macOS 13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双循环机制：改进工作本身 + 每周评审并试运行新规则（改的是方法文本，非模型权重）
- 一个窗口接入多个已安装的 agent CLI，复用其登录、模型与工具
- shell 检查型 monitors 无 token 消耗，仅在有变化时唤醒 agent
- iPhone 端 Cetus Remote 端到端加密审批与对话

## 适用场景

- 把一个持续数周的目标交给 agent 并定期审批其计划
- 把散落各处的 Claude Code/Codex 会话收进一个审批看板
- 用 cron/定时任务让 prompt 周期性运行并汇总审阅

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L59: Claude Code in one window, Codex in another, scheduled jobs reporting somewhere else. Sooner or later each one stop
> L63: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,
> L7:  Free, open-source Mac app. Runs on Claude Code, Codex, DeepSeek Harness, OpenCode, Grok Build, Kimi CLI, and Antigr

## 星数曲线

```mermaid
xychart-beta
    title "williamjinq/cetus 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 150 --> 155
    line [153, 152, 151, 153, 154, 154]
```

2026-12-09 153 → 2027-01-01 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e96ead896a1c` · [字段定义](../../DATASET.md)*
