# surveyjs/surveyjs-wordpress

⭐ 47 · PHP · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/surveyjs/surveyjs-wordpress) · [官网](https://wordpress.org/plugins/surveyjs/) · 组织维护

**WordPress 插件：AI/模板创建联系表单、问卷与测验**

运行在开源 SurveyJS Form Library 之上的 WordPress 插件，支持联系表单、问卷、测验与多页表单，通过区块或短代码嵌入页面，数据保留在站点本地。AI 部分：表单编辑器内置 AI 聊天（需站点主配置 Anthropic/OpenAI/Google API key，WordPress 7.0+ AI Client），支持从图片/扫描件重建表单、语音听写与联网搜索；另提供 MCP 接入（需 WordPress 6.9+ 与 MCP Adapter 插件），可从 Claude Desktop、Cursor、VS Code 等客户端读写表单，默认只读、写入进入草稿需人工保存。视觉表单设计器、PDF 导出与分析由免费的 Add-On 提供（Survey Creator 为商业组件）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天创建/编辑表单，支持从照片或扫描件重建表单
- MCP 集成：Claude Code、Cursor、VS Code 等客户端可编辑表单，默认只读、写入走草稿机制
- 98 个内置模板（22 类）与从 WPForms、Contact Form 7 等五个插件的导入
- 邮件通知/自动回复、CAPTCHA、GDPR 勾选、Slack/Mailchimp/Zapier 集成与 webhook，密钥 libsodium 加密

## 适用场景

- 在 WordPress 站点上搭建联系表单、问卷和测验
- 用自己的 AI 客户端通过 MCP 生成和修改表单
- 把已有 WPForms/Gravity Forms 等表单及数据迁移过来
- 表单提交时发送邮件通知并推送到 Slack/Zapier

## 场景标签

 · 领域:建站/表单工具

## 证据(README 行号)

> L3: SurveyJS Forms for WordPress is a WordPress plugin for contact forms, surveys, quizzes and multi-page forms. Forms r
> L28: - **Edit forms from your own AI app** (Claude Desktop, Claude Code, Cursor, Codex, GitHub Copilot in VS Code or ano
> L30: - **AI chat** (AI assistant button on every SurveyJS Forms screen and in the form editor; Create with AI on Add New

## 星数曲线

```mermaid
xychart-beta
    title "surveyjs/surveyjs-wordpress 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-24"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-04 47 → 2026-12-24 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cf5b5719b469` · [字段定义](../../DATASET.md)*
