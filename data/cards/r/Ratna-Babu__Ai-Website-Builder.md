# Ratna-Babu/Ai-Website-Builder

⭐ 227 · TypeScript · 推送 2026-12-12 · [GitHub](https://github.com/Ratna-Babu/Ai-Website-Builder) · [官网](https://ai-website-builder-mu.vercel.app) · 个人维护

**给普通用户/开发者：自然语言与截图即时生成可运行 React 网站**

浏览器内运行的 AI 网站构建应用：将一句话或截图交给所选大模型，流式生成完整 Next.js/Vite 项目，并经 WebContainers 在浏览器标签页内执行 npm install 与热更新预览。用户自带各服务商 API key（服务端 AES-256-GCM 加密存储）；支持先出设计方案再构建、视觉选中元素改样式、增量编辑、版本快照与模型过载自动回退。后端依赖 Supabase（数据库、认证、限流），可一键发布到自有 Netlify 账户或导出 zip。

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

- Node/npm/Vite 经 WebContainers 在浏览器内实时运行生成项目
- 多模型接入：Anthropic/OpenAI/Google/Groq 等，含任意 OpenAI 兼容端点
- 视觉编辑：选中预览元素做 AST 级 JSX 精确修改，可撤销
- 模型过载自动回退备份模型、回复中断自动续写、错误一键 AI 修复

## 适用场景

- 用自然语言快速生成一个可直接运行的落地页或原型站
- 把设计稿截图交给视觉模型重建为工作页面
- 在线调整生成代码的样式与文案后一键发布到 Netlify
- 浏览社区作品库并 fork 他人项目继续修改

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Turn a sentence (or a screenshot) into a real, running React app — built live in your browser,
> L35: - 🧠 **Any model, your keys.** Claude, GPT, Gemini, Grok, Groq, DeepSeek, Mistral, OpenRouter — or any OpenAI-compat

## 星数曲线

```mermaid
xychart-beta
    title "Ratna-Babu/Ai-Website-Builder 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13"]
    y-axis "stars" 222 --> 228
    line [223, 224, 225, 224, 225, 226, 227, 227]
```

2026-11-14 223 → 2026-12-13 227（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `55c55e604b7a` · [字段定义](../../DATASET.md)*
