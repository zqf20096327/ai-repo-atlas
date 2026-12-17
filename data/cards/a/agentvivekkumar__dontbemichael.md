# agentvivekkumar/dontbemichael

⭐ 1,529 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**面向小企业的本地多 agent 桌面办公应用，基于已有 Claude 订阅**

Electron 桌面应用，在本机运行一支由 Claude Code agent 组成的小企业团队（财务、客服、销售、营销等），由办公室经理 Michael 路由任务。每个成员有独立文件夹与记忆，各绑定业务邮箱（IMAP/Gmail 等），支持定时任务、发送审批、记忆整理、循环失败熔断与可视化办公场景。运行依赖用户已有的 Claude 订阅或 Anthropic API key，支持 macOS 与 Windows 11，提供安装包下载，Outlook/Microsoft 365 暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个团队成员为独立 Claude Code agent，拥有自己的文件夹与记忆
- 多邮箱接入（Gmail/IMAP 等），按角色分配读取与发送权限，支持审批后发送
- Michael 统一路由任务，每小时运行站会，仅在需要决策时通知用户
- 本地运行，邮箱密码加密存储，附件不执行、不跨成员文件夹

## 适用场景

- 让 AI 团队分工处理小企业的客服、销售、财务邮件
- 自动按小时检查支持邮箱并回复，关键决策留给用户
- 按行业模板快速组建（餐饮/零售/SaaS 等）预设团队

## 场景标签

`多智能体` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L38: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L40: Each team member is a Claude Code agent with a specific role
> L45: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 498 --> 1622
    line [591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512, 1529]
```

2026-11-18 591 → 2026-12-17 1,529（+938）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `01b754739f9b` · [字段定义](../../DATASET.md)*
