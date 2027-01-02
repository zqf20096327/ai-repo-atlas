# littlebearapps/outlook-assistant

⭐ 43 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/littlebearapps/outlook-assistant) · [官网](https://littlebearapps.com/builds/outlook-assistant/) · 组织维护

**连接 AI 助手与 Outlook 邮箱/日历/联系人的 MCP 服务器**

通过 Model Context Protocol 将 AI 助手接入 Microsoft Outlook：提供 22 个工具覆盖邮件搜索/阅读/发送/草稿、批量标记与导出（EML/MBOX/Markdown/JSON/CSV/HTML）、日历事件管理、联系人与会议室检索、共享邮箱访问、收件箱规则/分类/文件夹设置等。安全机制包括 dry-run 预览、发送前 mail tips、收件人白名单、会话限流、OUTLOOK_READ_ONLY 只读模式与 MCP 注解。支持 Outlook.com 个人账户与 Microsoft 365 工作/学校账户，部分功能按账户类型有差异。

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
- 渐进式搜索回退并在 _meta.searchMetadata 报告实际命中的搜索方式
- 破坏性操作防护：dry-run、白名单、限流、OUTLOOK_READ_ONLY 模式
- DKIM/SPF/DMARC 原始邮件头取证访问与 delta sync 增量同步

## 适用场景

- 在 AI 客户端对话中直接搜索、阅读并起草 Outlook 邮件回复
- 批量导出搜索结果或整个会话线程用于归档
- 通过 AI 助手调查可疑邮件的钓鱼头信息
- 让 agent 持续监控邮箱增量变更并自动化整理收件箱

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Outlook Assistant connects AI assistants to your Microsoft Outlook account through the Model Context Protocol. Ask 
> L118: **Destructive action safeguards** — Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempo

## 星数曲线

```mermaid
xychart-beta
    title "littlebearapps/outlook-assistant 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-12-04 42 → 2027-01-02 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4607d3b1cb75` · [字段定义](../../DATASET.md)*
