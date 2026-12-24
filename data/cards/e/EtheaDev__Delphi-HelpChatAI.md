# EtheaDev/Delphi-HelpChatAI

⭐ 15 · Pascal · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/EtheaDev/Delphi-HelpChatAI) · [官网](https://ethea.it/docs/helpchatai/) · 组织维护

**给 Delphi 应用加应用内 AI 帮助助手的组件**

面向 Delphi 开发者的 VCL 与 FireMonkey 组件：在应用角落放置聊天气泡，最终用户提问用法问题时，组件从应用自身文档构建的索引（help-index.json）中检索并回答，可离线用 docsearch provider（无需 API key），也可接入 Claude/OpenAI/Gemini 或本地模型并引用来源；回答注入当前屏幕上下文并流式渲染为 HTML。支持 F1 上下文帮助、多个助手 profile、注册动作让助手操作表单、PDF/图片附件、导出为 PDF，引擎可运行在服务端以避免把 API key 分发到用户机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从应用自身 Markdown 手册构建文档索引，docsearch provider 离线回答且无需 API key
- 回答注入屏幕上下文（活动窗体、HelpKeyword、活动标签页）并流式输出安全 HTML
- 支持多 provider（claude/openai/gemini/本地模型）与多模型切换，openai provider 兼容 Azure OpenAI、Groq、OpenRouter、Mistral、DeepSeek、Ollama、LM Studio
- 可注册动作与技能让助手读取/填写表单、执行菜单命令，用户确认后才生效

## 适用场景

- 给 Delphi 业务应用加上能回答使用问题的应用内助手
- 按窗体划分多个领域专家助手，各自对应手册的一部分
- 在内网环境用本地模型回答，数据不出用户机器

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L14: ## An in-app AI help assistant for your VCL and FireMonkey applications
> L45: 1. You build a **documentation index** (`help-index.json`) from the Markdown pages of your
> L49: 3. A **provider** answers. `docsearch` finds the right page offline and quotes it, with no API

## 星数曲线

```mermaid
xychart-beta
    title "EtheaDev/Delphi-HelpChatAI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-23 15 → 2026-12-24 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ca029a7e5c36` · [字段定义](../../DATASET.md)*
