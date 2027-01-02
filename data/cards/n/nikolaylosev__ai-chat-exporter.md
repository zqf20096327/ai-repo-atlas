# nikolaylosev/ai-chat-exporter

⭐ 14 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nikolaylosev/ai-chat-exporter) · 个人维护

**把九个 AI 聊天平台的对话与附件导出为 Markdown 的 Chrome 扩展**

Chrome 浏览器扩展，通过各平台网页端使用的内部接口读取用户自己的会话，将对话保存为 Markdown（含 YAML frontmatter、思考/搜索/工具调用的折叠块），并把聊天中的上传文件、生成图片、artifacts 等按原始格式存入独立文件夹；支持 Claude、Gemini、Grok、ChatGPT、DeepSeek、Qwen、Alice AI、GigaChat、Perplexity 九个平台，可导出项目与 Gemini 笔记本，输出可直接放入 Obsidian 仓库。扩展无服务器、无遥测，数据留在本机。README 声明项目仍在开发中，且各平台接口变更可能导致失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持九个平台的对话批量导出（搜索、日期过滤、勾选）
- Markdown/HTML/JSON/.docx 多种输出格式，含思考与引用的折叠块
- 项目（Claude/ChatGPT/Grok/Qwen）与 Gemini 笔记本整体导出
- 无服务器无遥测，可直写 Obsidian 仓库或通过 Local REST API 插件

## 适用场景

- 把我的 Claude/ChatGPT 聊天记录和附件定期备份到本地
- 将 AI 对话整理进 Obsidian 知识库
- 批量导出一个项目下的全部对话与文件

## 场景标签

 · 领域:效率工具/数据导出

## 证据(README 行号)

> L9: A Chrome extension that saves your conversations from **claude.ai**, **gemini.google.com**, **grok.com**, **chatgpt.
> L16: > The extension reads your conversations through the same undocumented internal interfaces that the claude.ai, gemi
> L34: - Everything stays on your computer. The extension has no server, no analytics and no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "nikolaylosev/ai-chat-exporter 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2027-01-02"]
    y-axis "stars" 2 --> 15
    line [3, 10, 11, 12, 14, 14]
```

2026-11-27 3 → 2027-01-02 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61201e9e86f4` · [字段定义](../../DATASET.md)*
