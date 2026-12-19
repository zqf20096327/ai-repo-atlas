# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 个人维护

**MCP 服务器：让 AI 助手直接管理 Outlook 邮件、日历与联系人**

通过 Model Context Protocol 将 AI 助手连接到 Microsoft Outlook 账户，提供 22 个工具，覆盖邮件搜索/读取/发送/草稿、日历事件管理、联系人 CRUD、文件夹与收件规则、共享邮箱（仅读取整理）、会议室查询。安全机制包括每个工具的 MCP 注解、发送前 dry-run 预览与 mail tips、收件人白名单、会话限流、OUTLOOK_READ_ONLY 只读模式，以及向客户端下发模型指令（将邮件内容视为数据而非指令）。支持 Outlook.com 个人账户与 Microsoft 365 工作学校账户，个人账户的 $search 限制通过最多 4 层渐进式搜索回退处理。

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

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则、分类、共享邮箱
- 破坏性操作防护：MCP 注解、dry-run、白名单、限流、OUTLOOK_READ_ONLY 模式
- 渐进式搜索：最多 4 层回退策略并在 _meta.searchMetadata 报告实际策略
- 邮件取证：原始头部访问 DKIM/SPF/DMARC/投递链/垃圾邮件分数
- delta sync 增量同步仅返回上次检查后的变更

## 适用场景

- 在对话中让 AI 助手搜索、阅读并起草邮件回复
- 批量整理收件箱：标记、移动、分类、导出搜索结果
- 调查可疑邮件的头部的钓鱼/合规线索
- 通过 AI 助手安排会议、管理联系人与外出自动回复

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  MCP server for Outlook email, calendar, and contacts — let your AI assistant manage your inbox directly from the co
> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 
> L67: **22 tools total** — consolidated from 55 for optimal AI performance. See the Tools Reference for complete paramete

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-27", "2026-12-19"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-20 40 → 2026-12-19 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d9abbb6352c1` · [字段定义](../../DATASET.md)*
