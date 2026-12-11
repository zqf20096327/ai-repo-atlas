# haru/redmine_ai_helper

⭐ 112 · Ruby · MIT · 推送 2026-12-10 · [GitHub](https://github.com/haru/redmine_ai_helper) · [官网](https://www.redmine.org/plugins/redmine_ai_helper) · 个人维护

**给 Redmine 加 AI 聊天、Agent、补全与向量搜索的插件**

Redmine 插件，在界面右侧添加 AI 聊天侧边栏（可切换为可移动弹窗），提供问题搜索与摘要、仓库代码解释、子任务生成、行内补全、错别字检查、待办建议、负责人推荐、自定义命令、项目健康报告（支持 REST API 与 cron 定时生成）等功能。支持多模态附件分析（图片/PDF/音频等）与多种 AI 模型服务；集成 MCP Server，向量搜索依赖 Qdrant（相似问题与重复问题检测需先配置向量搜索）。另提供 Chat Channel Gateway，可从 Slack 等外部聊天工具使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天侧边栏与多模态附件分析（图片/PDF/音频等）
- 向量搜索支持相似问题检索与重复问题检测（依赖 Qdrant）
- MCP Server 集成与多 AI 模型/服务支持
- 项目健康报告生成、历史对比与 Markdown/PDF 导出，REST API 可用 cron 调度

## 适用场景

- 在 Redmine 内用 AI 摘要问题、生成子任务和评论草稿
- 提交新问题前用向量搜索检查重复问题
- 定期自动生成项目健康报告并跟踪趋势
- 从 Slack 中直接向 Redmine AI 助手提问

## 场景标签

`AI 助手` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L13: The Redmine AI Helper Plugin adds AI chat functionality to Redmine, enhancing project management efficiency through
> L33: - MCP server integration
> L34: - Vector search using Qdrant

## 星数曲线

```mermaid
xychart-beta
    title "haru/redmine_ai_helper 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-25", "2026-12-09", "2026-12-11"]
    y-axis "stars" 106 --> 113
    line [107, 109, 111, 112, 112]
```

2026-11-12 107 → 2026-12-11 112（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ddf076632c1f` · [字段定义](../../DATASET.md)*
