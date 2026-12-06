# surveyjs/surveyjs-wordpress

⭐ 47 · PHP · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/surveyjs/surveyjs-wordpress) · [官网](https://wordpress.org/plugins/surveyjs/) · 组织维护

**WordPress 表单/问卷/测验插件，支持 AI 建表与 MCP 接入**

WordPress.org 上的免费插件，用于联系表单、问卷、测验和多页表单，表单运行于开源 SurveyJS Form Library，通过区块或短代码嵌入页面，条目、邮件和上传文件留存本站。功能含 98 个内置模板、回收站、浏览/转化统计、从 WPForms/Contact Form 7 等导入、邮件通知与自动回复、加密存储的服务集成（Slack/Mailchimp/Zapier/webhooks）。AI 部分：通过 WordPress 7.0+ AI Client 接入 Anthropic/OpenAI/Google key 的对话建表，以及 MCP 协议让 Claude Desktop/Cursor 等编辑表单，写入走草稿机制、密钥脱敏、条目读取默认关闭。可视化设计器与 PDF 导出/分析以独立免费 add-on 分发（因 GPL 兼容性）。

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

- Create with AI 从空白/模板/图片（纸质表单扫描件）生成表单
- MCP 服务端让 Claude Desktop、Claude Code、Cursor 等 AI 应用编辑表单（默认只读，写入需显式开启）
- AI 写入全部进草稿，人工点击保存才生效，含密钥脱敏与 Secrets 保护
- 98 个内置模板 22 类，支持从 5 个主流 WordPress 表单插件导入表单与条目

## 适用场景

- 在 WordPress 站点收集联系表单、问卷与测验
- 用对话式 AI 快速生成和调整表单 JSON
- 表单提交后向站主发通知并向受访者自动回复
- 通过 webhook 或 Slack/Mailchimp 连接分发提交数据

## 场景标签

 · 领域:应用软件/表单工具

## 证据(README 行号)

> L3: SurveyJS Forms is a WordPress plugin for contact forms, surveys, quizzes and multi-page forms. Forms run on the open
> L28: - **Edit forms from your own AI app** (Claude Desktop, Claude Code, Cursor, Codex, GitHub Copilot in VS Code or ano
> L30: - **AI chat** (AI assistant button on every SurveyJS Forms screen and in the form editor; Create with AI on Add New

## 星数曲线

```mermaid
xychart-beta
    title "surveyjs/surveyjs-wordpress 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-04 47 → 2026-12-06 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `afaaa3e252f2` · [字段定义](../../DATASET.md)*
