# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 组织维护

**让 AI 助手在对话中直接管理 Outlook 邮件、日历与联系人的 MCP 服务器**

通过 Model Context Protocol 将 AI 助手接入 Microsoft Outlook：提供 22 个工具覆盖邮件搜索/阅读/发送/草稿、日历事件管理、联系人与组织目录、收件箱规则、分类、文件夹、共享邮箱与会会议室查询。支持 dry-run 预览、发送速率限制、收件人白名单、只读模式与增量 delta 同步；针对个人账户 $search API 限制实现最多 4 层搜索回退策略。通过 npm 分发，需 Microsoft 账户经设备码授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则与设置
- 发送安全控制：dry-run 预览、邮件提示、速率限制、收件人白名单
- OUTLOOK_READ_ONLY 只读模式与 MCP 注解标注破坏性操作
- 渐进式搜索回退策略并在 _meta.searchMetadata 报告实际策略

## 适用场景

- 在对话中让 AI 助手搜索、总结并起草邮件回复
- 通过 AI 会话配置外出自动回复、工作时间和收件箱规则
- 批量导出邮件线索为 Markdown/EML/MBOX 等格式
- 调取完整邮件头（DKIM/SPF/DMARC）做钓鱼调查

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 
> L67: **22 tools total** — consolidated from 55 for optimal AI performance. See the Tools Reference for complete paramete

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-28 42 → 2026-12-27 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db1acd2a6bab` · [字段定义](../../DATASET.md)*
