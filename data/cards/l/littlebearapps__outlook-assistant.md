# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 个人维护

**连接 AI 助手与 Outlook 邮箱/日历/联系人的 MCP server**

通过 Model Context Protocol 将 AI 助手接入 Microsoft Outlook 账户，提供 22 个工具（由 55 个合并而来），覆盖邮件搜索/读取/发送/草稿、日历事件管理、联系人 CRUD、文件夹与收件规则、共享邮箱和会议室查询。安全机制包括工具级 MCP 注解、只读模式、发送限速、收件人白名单与 dry-run 预览。支持个人 Outlook.com 与工作/学校 Microsoft 365 账户，个人账户下 $search 受限时自动回退多种搜索策略。通过 npm 安装。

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

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则与设置
- 安全控制：只读模式、dry-run、会话限速、收件人白名单
- 渐进式搜索：$search 受限时最多 4 种策略自动回退
- 邮件取证：DKIM/SPF/DMARC 原始头访问与 delta 增量同步

## 适用场景

- 在对话中直接让 AI 助手搜索、总结并起草邮件回复
- 通过 AI 客户端管理日历会议与联系人
- 批量导出邮件线程用于归档或合规审查
- 调查钓鱼邮件的原始投递链路

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 
> L67: **22 tools total** — consolidated from 55 for optimal AI performance. See the Tools Reference for complete paramete

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-24"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-25 41 → 2026-12-24 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c4d79a6fa246` · [字段定义](../../DATASET.md)*
