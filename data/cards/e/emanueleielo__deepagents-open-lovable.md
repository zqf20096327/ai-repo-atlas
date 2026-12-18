# emanueleielo/deepagents-open-lovable

⭐ 115 · TypeScript · 推送 2026-12-09 · [GitHub](https://github.com/emanueleielo/deepagents-open-lovable) · 个人维护

**开源对话式前端开发平台：自然语言生成完整 React 应用**

基于 DeepAgents 与 LangGraph 构建的本地开发平台，由 Python 后端（langgraph dev 运行于 2024 端口）与 React/Vite 前端组成。用户以自然语言描述应用，主 agent 结合设计与图像检索等子 agent 生成基于 Next.js、Tailwind CSS、shadcn/ui 的代码，提供文件系统管理界面，完成的变更可部署为 Vercel 预览 URL（需 VERCEL_API_TOKEN）。要求 Python 3.11+、Node.js 20+ 与 Anthropic API key，README 提示其为本地开发工具、无用户认证，模型写入的构建代码需按不可信代码对待。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言对话生成 React/Next.js 前端代码
- 子 agent 架构：designer 与图像研究 agent 协同主 agent
- 每次变更部署到 Vercel 预览 URL 并实时展示
- 支持通过 tools.py/subagents.py/SKILL.md 自定义工具、子 agent 与技能

## 适用场景

- 用对话方式从零生成一个 React 前端应用
- 在本地界面中浏览并编辑 agent 生成的项目文件
- 一键部署到 Vercel 获得可分享的预览链接

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An open-source AI-powered frontend development platform built on DeepAgents and LangGraph. Generate complete React a
> L9: This platform enables you to build frontend applications by simply describing what you want. The AI agent understand
> L133: - DeepAgents - AI agent framework

## 星数曲线

```mermaid
xychart-beta
    title "emanueleielo/deepagents-open-lovable 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-29", "2026-12-18"]
    y-axis "stars" 113 --> 116
    line [114, 115, 115]
```

2026-11-19 114 → 2026-12-18 115（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `10b3b2fa9474` · [字段定义](../../DATASET.md)*
