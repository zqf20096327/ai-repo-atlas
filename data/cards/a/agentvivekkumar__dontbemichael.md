# agentvivekkumar/dontbemichael

⭐ 1,597 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**面向小企业的本地多 Agent 桌面应用，复用 Claude Code 订阅**

Don't Be Michael 是一款 Electron 桌面应用，在本机运行一支由 Claude Code agent 组成的虚拟办公室：每个角色（财务、客服、销售、市场等）有独立文件夹与记忆，主管 Michael 负责路由任务、每小时内站会并只上抛需用户决策的事项。邮箱按岗位分配（Gmail/IMAP 等），支持审批发送、草稿模式与定时查收；提供招聘向导、持久记忆整理、办公可视化界面。依赖已有的 Claude 订阅或 Anthropic API key，暂不支持 Outlook/Microsoft 365。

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

- 每个岗位一个 Claude Code agent，带独立文件夹与可整理的持久记忆
- 按岗位绑定多个邮箱，支持审批后发送/草稿/免审批三类发送策略
- Michael 主管机制：任务路由、每小时 standup、Needs you 决策看板
- 本地运行，邮箱密码加密保存在本机，附件拒绝可执行文件

## 适用场景

- 让 AI 团队按岗位分工处理小企业的客服与销售邮箱
- 财务、行政等职能由定时任务自动查收处理邮件
- 只审批关键决策，把日常事务交给办公室里的 agent

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L37: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L39: Each team member is a Claude Code agent with a specific role
> L179: suggests a starter team: you pick who joins and where each one works. The last step, Get Michael ready, installs C

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 492 --> 1697
    line [593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512, 1529, 1544, 1550, 1559, 1562, 1570, 1573, 1579, 1583, 1588, 1589, 1597, 1597]
```

2026-11-30 593 → 2026-12-29 1,597（+1,004）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c46456f22808` · [字段定义](../../DATASET.md)*
