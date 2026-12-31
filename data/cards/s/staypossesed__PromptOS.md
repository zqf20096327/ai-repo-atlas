# staypossesed/PromptOS

⭐ 17 · TypeScript · 推送 2026-12-26 · [GitHub](https://github.com/staypossesed/PromptOS) · [官网](https://www.umprompt.com/) · 个人维护

**把粗略想法转成可执行提示词的 AI 提示词构建工作区**

面向普通用户（无需学习提示词工程）的 Web 工作区：以日常任务为入口，通过少量问答澄清，将粗略想法生成面向特定工具（Claude、Cursor、ChatGPT 等）的结构化提示词，支持可选评分、保存/重开/精炼/导出、私有上下文库与提示包。技术栈为 Next.js 15 + Supabase（认证与 PostgreSQL 行级安全）+ Vercel AI SDK（Anthropic/OpenRouter 后端）+ Stripe 计费，附 Chrome 侧边栏扩展。免费额度有限（注册账户每周 7 次，访客 1 次试用），付费订阅与买断通过 Stripe 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 问答式引导流程：最多两轮澄清问题后生成提示词
- 支持 Anthropic 与 OpenRouter 双后端，模型注册表匹配提供商
- 私有库：上下文配置与可复用 playbook（需 Supabase workspace.sql）
- Chrome 侧边栏扩展，支持英/西/俄三语界面

## 适用场景

- 为 Claude/ChatGPT 等工具快速写出结构化提示词
- 保存与复用个人上下文偏好和提示词模板
- 在浏览器侧边栏中随时优化请求

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Umprompt helps people describe what they want without learning prompt engineering. Start with an everyday task, answ
> L74: |AI|Vercel AI SDK 4 with Anthropic and OpenRouter providers|

## 星数曲线

```mermaid
xychart-beta
    title "staypossesed/PromptOS 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `df8f7c3b257d` · [字段定义](../../DATASET.md)*
