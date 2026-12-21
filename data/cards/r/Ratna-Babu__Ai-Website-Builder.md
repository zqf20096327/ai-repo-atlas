# Ratna-Babu/Ai-Website-Builder

⭐ 229 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/Ratna-Babu/Ai-Website-Builder) · [官网](https://ai-website-builder-mu.vercel.app) · 个人维护

**自然语言生成 React 网站的浏览器端 AI 构建工具**

Forgely 是一个网页应用：用户输入一句话或贴截图，AI 流式生成完整的 Vite + React + Tailwind 项目并在浏览器内的 WebContainers 开发环境实时运行。支持 Plan 模式先出设计方案、预览中点选元素直接改源码、版本历史快照与恢复、增量编辑、模型故障自动切换备用模型并续写，一键发布到自己的 Netlify 账户。用户自带 API key（AES-256-GCM 加密存储），需自备 Supabase 数据库，本地部署依赖 Node 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 家 AI 供应商加任意 OpenAI 兼容端点，用户自带 key
- 浏览器内 WebContainers 运行 Node/npm/Vite 开发环境，热更新
- 每轮对话生成版本快照，支持逐文件 diff 与恢复
- 生成失败自动切换备用模型并续写被截断的回复

## 适用场景

- 用一句话描述生成一个可运行的 React 网站项目
- 上传设计稿截图让视觉模型重建为可编辑页面
- 在预览中点选元素微调样式并保留版本历史
- 一键将生成的网站发布到自己的 Netlify

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Forgely writes a real React app, runs it in your browser next to the chat,
> L33: One prompt in, a finished and running site out. Every file is streamed into a real dev environment inside the brows
> L181: **You'll need:** Node 22+, a free Supabase project, and an API key for at least one model provider.

## 星数曲线

```mermaid
xychart-beta
    title "Ratna-Babu/Ai-Website-Builder 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 223 --> 230
    line [224, 225, 224, 225, 226, 227, 228, 227, 228, 229, 229]
```

2026-11-22 224 → 2026-12-21 229（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `093bd387b2ec` · [字段定义](../../DATASET.md)*
