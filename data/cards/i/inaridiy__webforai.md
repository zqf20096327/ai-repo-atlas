# inaridiy/webforai

⭐ 83 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/inaridiy/webforai) · [官网](https://webforai.dev) · 个人维护

**给人类与 AI Agent 用的 HTML 转 Markdown 库/CLI/API**

TypeScript 编写的 HTML→Markdown 转换工具，提供三种使用形式：npm 库、npx CLI（附带 Agent Skill）、托管爬取 API。Reader 模式提取正文用于阅读、摘要、RAG 与嵌入；Agent 模式附加链接区段供 Agent 决定下一步访问，作者给出的基准显示 token 约减半。库本身不发请求，可在 Node.js、Cloudflare Workers 与浏览器运行；需要浏览器渲染或代理时用托管 API（每月 1,000 免费额度）。README 含与 Trafilatura、Defuddle、Readability+Turndown 等转换器的基准对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Reader 模式输出正文 Markdown，Agent 模式追加导航链接区段
- 可在 Node.js、Cloudflare Workers、浏览器运行，库自身不 fetch
- CLI 附带 Agent Skill，可通过 Claude Code / Codex / pi 插件安装
- 代码块保留为代码块、表格保持 GFM、KaTeX/MathJax 转 LaTeX

## 适用场景

- 为 RAG 与嵌入流水线把网页正文转成 Markdown
- 让编码 Agent 用 CLI 读取网页文档内容
- 托管 API 批量爬取整站并生成 llms.txt
- 保留代码块与表格的网页归档转写

## 场景标签

`网页抓取` `RAG` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Any HTML to the cleanest Markdown, for humans and AI agents.
> L64:  breadcrumbs — so an agent can decide which page to open next.
> L78: rate-limited demo without a key). Coding agents learn the CLI from its Agent Skill:

## 星数曲线

```mermaid
xychart-beta
    title "inaridiy/webforai 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-27", "2026-12-03"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-10-29 81 → 2026-12-03 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2d6780cfb3a2` · [字段定义](../../DATASET.md)*
