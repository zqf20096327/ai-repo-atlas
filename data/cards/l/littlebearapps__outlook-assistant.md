# littlebearapps/outlook-assistant

⭐ 43 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 组织维护

**通过 MCP 让 AI 助手直接管理 Outlook 邮件、日历与联系人**

基于 Model Context Protocol 的服务器，将 AI 助手接入 Microsoft Outlook 账户，提供 22 个工具，覆盖邮件搜索/阅读/发送/草稿、日历事件管理、联系人与组织目录、分类、文件夹、收件规则、邮箱设置、共享邮箱与会议室查找。安全机制包括破坏性操作注解与确认标记、OUTLOOK_READ_ONLY 只读模式、收件人白名单、会话速率限制、dry-run 预览以及发给客户端的模型指令（防提示注入）。支持个人 Outlook.com 与工作/学校 Microsoft 365 账户，两者功能存在差异。通过 npm 分发。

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

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则、设置等模块
- 破坏性操作注解 + 只读模式 + 白名单/速率限制的安全设计
- 邮件取证：DKIM/SPF/DMARC 等原始头信息访问
- delta 增量同步与渐进式搜索回退

## 适用场景

- 在对话中让 AI 助手搜索、总结并起草邮件回复
- 批量整理收件箱：移动、标记、分类、建规则
- 调查钓鱼邮件并做合规审计
- 让 agent 持续监视邮箱新邮件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-12-03 42 → 2027-01-01 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `889f31f7c109` · [字段定义](../../DATASET.md)*
