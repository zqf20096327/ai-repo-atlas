# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 组织维护

**Outlook 邮件/日历/联系人的 MCP 服务器，让 AI 助手直接管理邮箱**

通过 Model Context Protocol 将 AI 助手连接到 Microsoft Outlook 账户，提供 22 个工具，覆盖邮件搜索阅读、发送（带 dry-run 预览与白名单）、草稿、日历事件、联系人、文件夹/规则/分类、共享邮箱与会议室查询，支持 Markdown/EML/JSON/CSV/MBOX 等导出格式。安全机制包括每工具 MCP 注解、只读模式（OUTLOOK_READ_ONLY）、会话速率限制、delta 增量同步与服务器端指令注入。支持个人 Outlook.com 与工作/学校 Microsoft 365 账户，个人账户搜索功能有渐进式降级策略。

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

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则、共享邮箱
- 发送安全控制：dry-run 预览、收件人白名单、会话限速、只读模式
- 渐进式搜索：$search 受限时自动降级至 4 种策略并报告所用策略
- 邮件取证头访问（DKIM/SPF/DMARC/投递链）用于钓鱼调查

## 适用场景

- 在对话中让 AI 助手搜索、阅读并代拟邮件回复
- 通过 AI 助手安排会议、管理联系人与收件箱规则
- 批量导出邮件线索为 Markdown/EML/MBOX 等格式
- 调查可疑邮件的 DKIM/SPF/DMARC 头信息

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-26 41 → 2026-12-25 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1ced206fec2d` · [字段定义](../../DATASET.md)*
