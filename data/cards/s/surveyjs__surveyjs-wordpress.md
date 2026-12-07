# surveyjs/surveyjs-wordpress

⭐ 47 · PHP · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/surveyjs/surveyjs-wordpress) · [官网](https://wordpress.org/plugins/surveyjs/) · 组织维护

**给 WordPress 站长提供表单/问卷/测验构建，支持 AI 创建表单**

WordPress 插件，用于联系表单、问卷、测验与多页表单，表单基于开源 SurveyJS Form Library 运行，通过区块或短代码嵌入页面，条目与上传文件保存在本站。提供 98 个内置模板、Monaco 编辑器、表单视图/转化统计、回收站、从 WPForms/Contact Form 7 等导入。AI 部分：内置 AI 聊天（需站点自备 Anthropic/OpenAI/Google API key，WordPress 7.0+ AI Client）、AI 主题匹配、以及 MCP 集成让 Claude Desktop/Cursor 等客户端读写表单；AI 写操作先落草稿，需人工保存生效。Survey Creator 视觉设计器因商业许可移至独立 add-on。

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

- AI 聊天创建/编辑表单，支持附图/PDF/音频与听写
- MCP 只读默认、写操作落草稿需人工保存，密钥自动脱敏
- 从 WPForms、Contact Form 7、Ninja Forms、Fluent Forms、Gravity Forms 导入表单与条目
- 集成密钥用 libsodium 加密存储，Slack/Mailchimp/Zapier/webhook 通知

## 适用场景

- 在 WordPress 站点上收集联系表单与问卷回复
- 用自然语言或拍照让 AI 生成表单 JSON
- 通过 Claude/Cursor 等 MCP 客户端管理站点表单

## 场景标签

 · 领域:Web 开发/表单工具

## 证据(README 行号)

> L3: SurveyJS Forms for WordPress is a WordPress plugin for contact forms, surveys, quizzes and multi-page forms. Forms r
> L26: ### AI: chat and MCP
> L30: - **AI chat** (AI assistant button on every SurveyJS Forms screen and in the form editor; Create with AI on Add New

## 星数曲线

```mermaid
xychart-beta
    title "surveyjs/surveyjs-wordpress 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-04 47 → 2026-12-07 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d79ea69605d7` · [字段定义](../../DATASET.md)*
