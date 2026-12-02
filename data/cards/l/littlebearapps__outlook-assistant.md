# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 组织维护

**让 AI 助手通过 MCP 管理 Outlook 邮件、日历与联系人**

一个连接 Microsoft Outlook 账户的 MCP 服务器，提供 22 个工具，覆盖邮件搜索/读取/发送/草稿、日历事件管理、联系人、分类、文件夹、收件规则、共享邮箱与会议室查询，支持 Claude、GitHub Copilot、Cursor、Windsurf 等任何 MCP 兼容客户端。安全机制包括 dry-run 预览、发送前 mail tips、会话速率限制、收件人白名单、只读模式（OUTLOOK_READ_ONLY）以及要求用户确认的危险操作注解。支持 Outlook.com 个人账户与 Microsoft 365 工作/学校账户，部分功能（共享邮箱、会议室搜索）仅限后者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则、文件夹与设置
- 发送类操作带 dry-run 预览、mail tips、速率限制与收件人白名单
- 原始邮件头访问（DKIM/SPF/DMARC/投递链）用于钓鱼调查
- delta sync 增量追踪与批量导出（EML/MBOX/Markdown/JSON/HTML/CSV）

## 适用场景

- 在对话中直接让 AI 助手搜索、阅读并起草回复邮件
- 为 AI agent 工作流配置只读模式的邮箱监控
- 批量导出邮件线程做归档或合规审查
- 通过 AI 助手配置外出自动回复与收件规则

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 40, 41, 42, 42]
```

2026-10-30 39 → 2026-12-02 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `494afa832656` · [字段定义](../../DATASET.md)*
