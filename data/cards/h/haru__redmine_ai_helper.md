# haru/redmine_ai_helper

⭐ 115 · Ruby · MIT · 推送 2026-12-31 · [GitHub](https://github.com/haru/redmine_ai_helper) · [官网](https://www.redmine.org/plugins/redmine_ai_helper) · 个人维护

**为 Redmine 添加 AI 聊天、智能补全与向量搜索的插件**

以 Redmine 插件形式提供，在界面右侧添加 AI 聊天侧边栏（可切换为可移动弹窗），功能包括 issue 搜索与摘要、从 issue 生成子任务、issue 描述与 wiki 的行内补全、拼写检查、基于历史与工作量的负责人推荐、待办建议，以及可导出 Markdown/PDF 的项目健康报告（含 REST API 与 cron 定时生成）。支持多模态附件分析、多种 AI 模型/服务接入、MCP server 集成，向量搜索依赖 Qdrant（相似 issue 搜索与重复检查需先配置）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天侧边栏/弹窗内嵌 Redmine，支持 issue 摘要、子任务生成、代码讲解
- 行内补全与拼写检查，补全行为可经 config.yml 调参
- 项目健康报告：历史对比、图表指令、Markdown/PDF 导出与 REST API 定时生成
- MCP server 集成与基于 Qdrant 的向量搜索

## 适用场景

- 在 Redmine 里让 AI 总结 issue、生成评论草稿与子任务
- 创建 issue 时检查重复项并推荐负责人
- 用 cron 定时生成项目健康报告并追踪趋势

## 场景标签

`聊天机器人` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L13: The Redmine AI Helper Plugin adds AI chat functionality to Redmine, enhancing project management efficiency through
> L32: - Supports multiple AI models and services
> L33: - MCP server integration

## 星数曲线

```mermaid
xychart-beta
    title "haru/redmine_ai_helper 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 110 --> 116
    line [111, 112, 113, 114, 115, 115]
```

2026-12-03 111 → 2027-01-01 115（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a433db7c8c52` · [字段定义](../../DATASET.md)*
