# Raven-Scout/Scout

⭐ 21 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Raven-Scout/Scout) · [官网](https://raven-scout.github.io/Scout/) · 组织维护

**读取工作工具并生成带出处晨报的本地后台 agent**

定时读取 Slack、Gmail、日历、Linear、GitHub 等工具，交叉核对后在本地生成带引用的待办清单与知识库；笔记为纯 Markdown，存于 ~/Scout 并纳入 git 管理，可撤销每次变更。冲突来源不会自行取舍，而是记录双方并进入人工复核队列。运行依赖用户自己的付费 Claude 计划与 Claude Code 登录，无 Scout 账号与服务器；支持 macOS 应用与 Linux 终端安装两种方式，不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每天约八次定时 run，读取已连接工具的变化并更新笔记
- 带出处的知识库：每条事实标注来源，冲突来源进入复核队列
- vault 为 git 仓库，变更可读可撤销
- MCP 服务器供其他 agent 按 token 与隐私视图查询 vault

## 适用场景

- 每天早上获得一份跨工具汇总的待办清单
- 多人协作信息分散在 Slack/邮件/工单中需要交叉核对
- 自托管可查询、带引用的知识库供其他 agent 使用

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: Scout reads the tools you already work in (Slack, email, your calendar, tickets, pull requests, meeting notes), chec
> L52: - **Run:** one short Claude Code session that Scout starts on your computer. A weekday has about eight on the sched
> L61: > Scout needs a **paid Claude plan**, and each run counts against your plan's usage like any other Claude Code sess

## 星数曲线

```mermaid
xychart-beta
    title "Raven-Scout/Scout 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-02 20 → 2026-12-31 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b0c826340280` · [字段定义](../../DATASET.md)*
