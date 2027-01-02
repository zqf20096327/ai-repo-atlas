# google/llm-sidebar-with-context

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/google/llm-sidebar-with-context) · 组织维护

**Chrome 侧边栏扩展：以浏览器标签页为上下文与 LLM 对话**

纯前端的 Chrome 扩展，在浏览器侧边栏中与 Gemini、本地 Ollama 或 OpenRouter 模型对话，最多可固定 6 个标签页内容作为上下文，支持 YouTube、Google Docs 与普通网页的内容提取，响应支持 Markdown 渲染。API key 与聊天记录均存于浏览器本地，无中间服务器；面向希望在浏览网页时直接调用 LLM 的 Chrome 用户。构建需 Node.js v20+ 与 npm，也可直接从 Chrome 应用商店安装。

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

- 固定最多 6 个标签页内容作为对话上下文
- 支持 Gemini / 本地 Ollama / OpenRouter 三种接入方式
- YouTube 视频与 Google Docs 内容提取
- API key 与聊天记录存储在浏览器本地，Ollama 请求不离开本机

## 适用场景

- 边浏览网页边就页面内容向 LLM 提问或生成摘要
- 总结 YouTube 视频内容
- 通过本地 Ollama 模型离线对话而不上传浏览数据

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: This Chrome Extension allows you to interact with Gemini, a local Ollama model, or an OpenRouter model in a sidebar,
> L17: - **Frontend Only:** This extension runs entirely in your browser. There is no middle-man server; your prompts are 
> L18: - **Context-Aware Chat:** Pin up to 6 tabs to use their content as context for your prompts.

## 星数曲线

```mermaid
xychart-beta
    title "google/llm-sidebar-with-context 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-03 36 → 2027-01-02 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a2e6dd3f8222` · [字段定义](../../DATASET.md)*
