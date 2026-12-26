# Ratna-Babu/Ai-Website-Builder

⭐ 230 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/Ratna-Babu/Ai-Website-Builder) · [官网](https://ai-website-builder-mu.vercel.app) · 个人维护

**开发者自托管：用提示词生成 React 网站并浏览器内实时编辑**

Forgely 是一个自托管的 AI 网站生成器：输入提示词或截图，模型以 <forge-artifact> 协议返回完整文件，在浏览器内 WebContainers 运行 Vite + React + Tailwind 开发环境并流式渲染预览。用户自带各厂商 API key（AES-256-GCM 加密存于服务端），支持增量编辑、点击元素改源码、版本历史、模型故障自动切换与续写、一键发布到自有 Netlify。本地运行需 Node 22+、Supabase 项目与至少一个模型 key；Safari 支持有限。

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

- 浏览器内 WebContainers 运行 Vite 开发环境，文件流式生成与热重载
- 8 类厂商加任意 OpenAI 兼容端点，用户自带 key 并加密存储
- 点击预览元素经 Babel + recast 映射到 JSX 源码编辑
- 备份模型切换、回复中断续写、版本快照与回滚

## 适用场景

- 用自然语言快速生成可在浏览器里直接运行的网站项目
- 上传设计稿截图让视觉模型重建为可用页面
- 自托管一套面向团队/社区的 AI 建站工具
- 把生成的 Vite 项目导出 zip 部署到自有 Netlify

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Forgely writes a real React app, runs it in your browser next to the chat,
> L85:  Works with Anthropic Claude, OpenAI GPT, Google Gemini, xAI Grok, Groq, DeepSeek, Mistral, OpenRouter, Ollama, LM 
> L181: **You'll need:** Node 22+, a free Supabase project, and an API key for at least one model provider.

## 星数曲线

```mermaid
xychart-beta
    title "Ratna-Babu/Ai-Website-Builder 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 223 --> 231
    line [225, 224, 225, 226, 227, 228, 227, 228, 229, 230, 230]
```

2026-11-27 225 → 2026-12-26 230（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `81fa6d2b4424` · [字段定义](../../DATASET.md)*
