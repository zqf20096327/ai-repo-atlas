# GrantTotinov/AIExporter

⭐ 31 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/GrantTotinov/AIExporter) · [官网](https://granttotinov.github.io/AIExporter/) · 个人维护

**把 15 个 AI 聊天站点的对话导出为 9 种格式的浏览器扩展**

一个免费的 Chrome/Edge/Firefox 扩展，将 ChatGPT、Claude、Gemini、DeepSeek、Grok 等 15 个 AI 聊天站点的对话导出为 PDF、Word、HTML、长图、Markdown、纯文本、JSON、CSV、Excel 九种格式。区别于滚动抓取 DOM 的做法，它调用各站点自己的会话 API，分页取回完整消息历史并按父子指针遍历对话分支；支持保留公式、图片、引用来源与思维过程，可自动备份到本地/GitHub/Google Drive，处理全部在浏览器本地完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过各站点自身会话 API 导出完整对话树，含分支路径
- 支持 9 种导出格式，Word 中公式转为可编辑的 Office Math 公式
- 支持定时自动备份到 Downloads、GitHub 私有仓库或 Google Drive
- 可打开 ChatGPT/Claude 官方数据导出 ZIP 并逐条搜索、批量保存

## 适用场景

- 定期备份自己在各 AI 聊天站点的全部对话
- 把 AI 回答导出为 Markdown 存入 Obsidian 或 Notion
- 将对话整理为 Excel 表格做内容分析
- 引用 AI 对话时生成 APA/MLA/Chicago 格式参考文献

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A free browser extension for Chrome, Edge and Firefox that exports your ChatGPT, Claude, Gemini, DeepSeek, Grok, Per
> L15: AI Exporter takes a different approach. It talks to the same conversation API that the ChatGPT web app itself uses,
> L25: - **Works on fifteen AI chat sites:** ChatGPT (`chatgpt.com`), Claude (`claude.ai`), Gemini (`gemini.google.com`), 

## 星数曲线

```mermaid
xychart-beta
    title "GrantTotinov/AIExporter 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 32
    line [20, 21, 23, 24, 25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-26 20 → 2026-12-25 31（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e06906ed7c6` · [字段定义](../../DATASET.md)*
