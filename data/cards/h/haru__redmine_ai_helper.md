# haru/redmine_ai_helper

⭐ 113 · Ruby · MIT · 推送 2026-12-19 · [GitHub](https://github.com/haru/redmine_ai_helper) · [官网](https://www.redmine.org/plugins/redmine_ai_helper) · 个人维护

**为 Redmine 项目管理加 AI 聊天、MCP 与向量搜索的插件**

以 Redmine 插件形式提供 AI 辅助功能：在 Redmine 界面右侧增加可弹出/拖动的 AI 聊天侧栏，支持问题检索、Issue 与 Wiki 内容摘要、源码解释、从 Issue 生成子任务、行内补全、拼写检查、待办与负责人建议、自定义提示命令等。集成 MCP Server，使用 Qdrant 做向量搜索以支撑相似 Issue 检索与重复检测；支持多模态附件分析（图片、PDF、音频等）与多种 AI 模型/服务。健康报告支持 Markdown/PDF 导出与 REST API 定时生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天侧栏与可复用自定义提示命令（全局/项目/用户三级）
- 基于 Qdrant 的向量搜索：相似 Issue 检索与重复 Issue 检测
- 集成 MCP Server，支持多模态附件分析
- 项目健康报告：历史追踪、图表指令、Markdown/PDF 导出与 REST API

## 适用场景

- 在 Redmine 里用 AI 摘要 Issue、生成评论草稿和子任务
- 创建新 Issue 前用向量搜索检查是否已有重复条目
- 用 cron 定时通过 REST API 自动生成项目健康报告

## 场景标签

`聊天机器人` `AI 助手` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L13: The Redmine AI Helper Plugin adds AI chat functionality to Redmine, enhancing project management efficiency through
> L33: - MCP server integration
> L34: - Vector search using Qdrant

## 星数曲线

```mermaid
xychart-beta
    title "haru/redmine_ai_helper 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 108 --> 114
    line [109, 111, 112, 113, 113]
```

2026-11-20 109 → 2026-12-19 113（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9cf73493ebf8` · [字段定义](../../DATASET.md)*
