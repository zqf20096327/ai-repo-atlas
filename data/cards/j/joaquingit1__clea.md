# joaquingit1/clea

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/joaquingit1/clea) · 个人维护

**在 Mac 上接管 Slack/GitHub/Jira 事务的开源工程 agent**

运行在 Apple Silicon Mac 上的开源工程 agent：读取 Slack 线程、DM、PR 与 Jira 工单，完成复现 bug、写测试、修复、跑仓库检查、自审 diff、开 draft PR、按用户口吻起草回复、准备 PR 评审等流程。架构为 worker 分阶段执行加独立 guard 进程管控写入，审批经 Touch ID 或 Slack 回应，状态存本地 SQLite。提供 dmg 安装包与源码运行两条路径，限制为仅 macOS、仅 Slack 与 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Slack 消息→复现→修复→测试→draft PR 的自动工作流
- 独立 guard 进程管控所有写入，消息发出与 PR 合并需用户 OK
- Watch / Ask first / Autonomous 三级信任档位
- 57 个脚本化场景模拟器（make sim）与 8 个真模型场景

## 适用场景

- 让 agent 在 Slack 线程里自动处理 bug 报告并开 draft PR
- 由 agent 按我的口吻起草并经我批准发出 Slack 回复
- 让 agent 读取同事的 PR 并准备逐行评审意见

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The open-source engineering agent that works your Slack, GitHub and Jira, on your Mac.
> L4:  Someone reports a bug in a thread. Clea reads it, finds the cause, fixes it, tests it
> L122: Clea thinks with the account you already have. Pick one in the first run:

## 星数曲线

```mermaid
xychart-beta
    title "joaquingit1/clea 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-05 9 → 2026-12-12 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `903140fdf7de` · [字段定义](../../DATASET.md)*
