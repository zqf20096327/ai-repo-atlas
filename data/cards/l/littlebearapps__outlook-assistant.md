# littlebearapps/outlook-assistant

⭐ 42 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant) · 组织维护

**Outlook 邮箱/日历/联系人 MCP server，供 AI 助手在会话中管理**

通过 Model Context Protocol 连接 AI 助手与 Microsoft Outlook 账户，提供 22 个工具覆盖邮件搜索读取发送、草稿、日历事件管理、联系人 CRUD、分类、文件夹与收件规则、共享邮箱访问、会议室查找与邮箱设置。安全机制包括每工具 MCP 注解、发送前 dry-run 预览与会话速率限制、收件人白名单、OUTLOOK_READ_ONLY 只读模式，以及将邮件内容视为数据而非指令的服务器指令。支持 Outlook.com 个人账户与 Microsoft 365 工作/学校账户，个人账户的受限搜索使用最多 4 层渐进回退策略。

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

- 22 个 MCP 工具覆盖邮件、日历、联系人、规则、文件夹、设置
- 发送前 dry-run、邮件提示、速率限制与收件人白名单等安全控制
- 渐进式搜索：受限账户上最多 4 种策略自动回退并报告元数据
- DKIM/SPF/DMARC 等原始邮件头取证访问

## 适用场景

- 在对话中让 AI 助手搜索、总结并代写回复邮件
- 用 AI 检查邮件头做钓鱼调查与合规审查
- 通过 delta sync 让 agent 持续监控收件箱变化
- 批量导出搜索结果为 EML/Markdown/JSON/CSV 等格式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 
> L118: **Destructive action safeguards** — Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d9dca71f7e1c` · [字段定义](../../DATASET.md)*
