# viktor-svirsky/todoist-ai-agent

⭐ 23 · TypeScript · ISC · 推送 2026-06-03 · [GitHub](https://github.com/viktor-svirsky/todoist-ai-agent) · 个人维护

**让 AI 在 Todoist 任务评论中回复 @ai 的多租户 SaaS**

多租户 SaaS 应用：用户通过 Todoist OAuth 一键接入，在任务评论中 @ai（触发词可自定义）即可获得 AI 回复，按任务保留完整对话历史。支持 Anthropic Claude 及任意 OpenAI 兼容 provider 的自带密钥模式，附带 Brave Search 联网搜索、URL 读取、图片与 PDF 等文件的多模态分析。后端为 Supabase Edge Functions（Deno 2 + TypeScript），前端 React 19，租户间通过 PostgreSQL Row Level Security 隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务评论 @ai 触发 AI 回复，按任务保留对话历史
- 自带密钥：支持 Anthropic 与任意 OpenAI 兼容 provider
- Brave Search 联网搜索、URL 读取与图片/PDF 附件分析
- Todoist OAuth 接入 + RLS 多租户数据隔离

## 适用场景

- 在 Todoist 任务下向 AI 提问优先级与计划建议
- 分享网页链接让 AI 读取内容并总结到评论
- 用自有 Anthropic/OpenAI 兼容 API 密钥驱动任务对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  A multi-tenant SaaS that brings AI-powered conversations to your Todoist tasks.
> L40: |**Bring your own key**|Supports Anthropic (Claude) and any OpenAI-compatible provider, with key validation before 

## 星数曲线

```mermaid
xychart-beta
    title "viktor-svirsky/todoist-ai-agent 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-28 23 → 2027-01-01 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1f3cc2130c6d` · [字段定义](../../DATASET.md)*
