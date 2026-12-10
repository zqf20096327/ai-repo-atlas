# agentvivekkumar/dontbemichael

⭐ 1,245 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**面向小企业的本地多 AI 办公室桌面应用**

一款 Electron 桌面应用，在本地运行为小企业组建的 AI 员工团队：按行业类型建议起步团队（财务、客服、销售、营销等角色），每个成员是一个 Claude Code agent，拥有独立文件夹与记忆；管理者 Michael 负责路由任务、每小时运行 standup，仅将需要决策的事项提交给用户。支持为每个角色分配独立邮箱（Gmail/IMAP 等）并设置发送权限、定时任务、审批流与熔断机制。依赖用户已有的 Claude 订阅或 Anthropic API key，暂不支持 Outlook/Microsoft 365。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个团队成员为独立 Claude Code agent，带专属文件夹与持续整理的记忆
- 按业务类型生成 Office Pack 起步团队，支持雇佣向导与角色去重检查
- 多邮箱接入（Gmail/Google Workspace/iCloud/Yahoo/Zoho/IMAP），密码本地加密存储
- 分级发送权限：直接发送/审批后发送/仅草稿，支持按类型一次性授权与撤销

## 适用场景

- 为小企业组建分部门的 AI 办公室处理邮件与日常事务
- 让 AI 客服/销售角色分角色值守不同业务邮箱
- 通过审批看板把控 AI 的对外邮件与决策

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L35: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L37: Each team member is a Claude Code agent with a specific role
> L42: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 14 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 525 --> 1310
    line [590, 591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245]
```

2026-11-11 590 → 2026-12-10 1,245（+655）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c7ef6932923d` · [字段定义](../../DATASET.md)*
