# KLim141/EDU-helper

⭐ 6 · TypeScript · 推送 2026-12-15 · [GitHub](https://github.com/KLim141/EDU-helper) · 个人维护

**面向 edu.stankin.ru 学生的浏览器 AI 答题助手扩展**

针对 STANKIN 大学 Moodle 平台（edu.stankin.ru）的浏览器扩展，解析题目文本、选项、MathJax/LaTeX 公式与受保护图片，调用 LLM 生成答案与可展开的解释，支持截图提问、深入追问、自动逐题请求与隐身模式（不插入 DOM，用隐藏点标记正确选项）。用户自带 API key，可配置系统提示词与学科档案，密钥仅存本地 browser.storage.local。通过 Releases 压缩包安装，或用 Node.js 20+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 Moodle 题目（文本/公式/伪表格/受保护图片）并在页面内嵌答案面板
- 4 类 provider：Google Gemini、OpenAI 兼容（含 Ollama/LM Studio）、Anthropic Claude、OpenCode
- 截图提问（vision）、深入追问、迷你聊天与 sessionStorage 缓存
- 隐身模式与快捷键 Alt+E/S/1/2/3

## 适用场景

- 在 edu.stankin.ru 测试页面上直接获取 AI 生成的答案与解释
- 配置本地 Ollama/LM Studio 避免付费 API
- 隐身模式下低调使用 AI 作答

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Расширение для Chrome, Edge, Яндекс.Браузера и Firefox — ИИ-помощник для `https://edu.stankin.ru/` (Moodle / СЭО 3KL
> L36: - **Ответы и мини-чат:** краткий ответ в одну строку с кнопкой копирования, раскрываемое пояснение (Markdown + LaTe
> L40: - **4 провайдера:** **Google Gemini** (Effort `MINIMAL`–`HIGH`), **OpenAI-совместимые** (OpenAI, OpenRouter, Groq, 

## 星数曲线

```mermaid
xychart-beta
    title "KLim141/EDU-helper 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-16 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b40c1510c48a` · [字段定义](../../DATASET.md)*
