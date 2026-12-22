# vincenzo-afk/vanta

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/vincenzo-afk/vanta) · [官网](https://vanta-exe.vercel.app) · 个人维护

**仅用免费模型的 Next.js 多模型 AI 聊天工作区**

基于 Next.js 的 Web 聊天应用，模型列表从 OpenRouter 的 $0 免费模型与 Gemini Flash 免费层实时构建，自动选择可用免费模型并在限流时回退。功能包括流式回答、长期记忆管理、DuckDuckGo 网页搜索与来源引用、文件（图片/PDF/文本）理解、Hugging Face 免费层的 FLUX.1 schnell 图像生成、Gemini Live 语音模式；聊天与记忆数据仅存于浏览器 localStorage。需 Node.js 22+ 与至少一个免费 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型列表实时取自 OpenRouter 免费模型与 Gemini Flash 免费层，付费模型不出现
- 限流时自动回退到下一个可用免费模型
- 记忆系统：可查看/添加/删除，并支持召回历史会话相关内容
- 聊天、记忆、设置仅存储在浏览器 localStorage

## 适用场景

- 用免费模型进行流式 AI 对话与文件问答
- 带来源引用的网页搜索问答
- 免费生成图像
- 浏览器语音交互（Gemini Live）

## 场景标签

`AI 助手` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: > A fast, clean AI chat app that runs entirely on **free** AI models, with streaming answers, memory, web search, fi
> L12: - **Free models only.** The model list is built live from OpenRouter's $0 models and the Gemini Flash free tier. Pa

## 星数曲线

```mermaid
xychart-beta
    title "vincenzo-afk/vanta 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `26425005d410` · [字段定义](../../DATASET.md)*
