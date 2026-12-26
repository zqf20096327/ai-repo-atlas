# medevs/smart-portfolio

⭐ 46 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/medevs/smart-portfolio) · [官网](https://medevsmaker.vercel.app) · 个人维护

**带 AI 聊天机器人、可回答个人相关问题的作品集网站模板**

基于 Next.js 15 的终端风格个人作品集网站，包含 Bento Grid 布局、Markdown 博客、明暗主题与 TypeScript 配置文件管理的内容板块。AI 部分为悬浮聊天组件：用 LangChain 构建 RAG 流程，内容切片经 OpenAI 生成嵌入存入 Supabase pgvector，检索用余弦相似度匹配，Vercel AI SDK 输出流式回答。部署需 Node.js 18.17+、Supabase 账户与 OpenAI API key，先执行迁移与嵌入生成脚本再启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangChain + Supabase pgvector 的 RAG 问答流程，余弦相似度检索
- Vercel AI SDK 流式输出的聊天组件
- 作品集内容（项目/技能/经历/教育）集中在 TypeScript 配置文件管理
- Markdown 博客支持阅读时长估算、代码高亮与目录

## 适用场景

- 为自己搭建一个访客可向 AI 提问的个人作品集网站
- 把个人简历、项目经历做成可语义检索的知识库
- 参考 Next.js + RAG 的集成实现

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: A modern, terminal-inspired portfolio website built with Next.js 15, featuring an AI-powered chatbot with RAG (Retri
> L7: - **AI-powered Chatbot**: Interactive portfolio exploration using LangChain and OpenAI, with vector search capabilit
> L43: 8. **AI Chat Widget**: Floating chatbot for interactive portfolio exploration

## 星数曲线

```mermaid
xychart-beta
    title "medevs/smart-portfolio 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 45 --> 48
    line [46, 47, 46, 46]
```

2026-11-27 46 → 2026-12-26 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `90ae881cb286` · [字段定义](../../DATASET.md)*
