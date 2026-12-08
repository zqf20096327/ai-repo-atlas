# google/llm-sidebar-with-context

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/google/llm-sidebar-with-context) · 组织维护

**浏览器侧边栏扩展：以多标签页为上下文与 LLM 对话**

Chrome 扩展，在侧边栏中与 Gemini、本地 Ollama 或 OpenRouter 模型对话，最多固定 6 个浏览器标签页的内容作为上下文。纯前端运行、无中间服务器，提示词从浏览器直接发往所选 API 或本地实例；API key 与聊天历史存于浏览器本地存储。支持 YouTube 视频、Google Docs 与普通网页的内容提取，回复以 Markdown 渲染。可从 Chrome Web Store 安装，也可克隆仓库用 npm 手动构建后加载。README 声明其为非官方 Google 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定最多 6 个标签页内容作为对话上下文，含 YouTube/Google Docs/网页提取
- 三种模型通道：Gemini API、本地 Ollama 实例、OpenRouter（含 top5 免费模型与自定义列表）
- 纯前端运行，API key 与聊天历史存储在浏览器本地
- 提供 Chrome Web Store 安装与源码构建两条途径

## 适用场景

- 边浏览边在侧边栏对当前阅读的网页提问与总结
- 总结 YouTube 视频内容
- 用本地 Ollama 模型处理浏览器页面内容，请求不出本机
- 通过 OpenRouter 在多个模型间切换对话

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: This Chrome Extension allows you to interact with Gemini, a local Ollama model, or an OpenRouter model in a sidebar,
> L17: - **Frontend Only:** This extension runs entirely in your browser. There is no middle-man server; your prompts are 

## 星数曲线

```mermaid
xychart-beta
    title "google/llm-sidebar-with-context 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-12-08"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-07 33 → 2026-12-08 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8b1fb8ad5335` · [字段定义](../../DATASET.md)*
