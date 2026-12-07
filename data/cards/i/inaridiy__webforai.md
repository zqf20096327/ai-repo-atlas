# inaridiy/webforai

⭐ 83 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/inaridiy/webforai) · [官网](https://webforai.dev) · 个人维护

**HTML 转 Markdown 的 TypeScript 库/CLI/API，服务人类与 AI agent**

提供库、CLI 与托管 API 三种形态的 HTML→Markdown 转换工具：Reader 模式抽取正文（用于阅读、摘要、RAG），Agent 模式额外输出站点链接供 agent 决定下一页。库本身无 Node 内置依赖、零运行时依赖，可在 Node.js、Cloudflare Workers 与浏览器运行，页面抓取交给可选 loaders（fetch/Playwright）。README 附基准对比数据，CLI 带 Agent Skill，可装入 Claude Code/Codex/pi。托管 API 提供浏览器渲染、代理与整站爬取，每月 1,000 免费额度。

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

- Reader 模式输出正文、Agent 模式追加链接区段
- 库零运行时依赖，可运行于 Node.js、Cloudflare Workers 与浏览器
- CLI 附 Agent Skill，支持装为 Claude Code/Codex/pi 插件
- 托管 API 支持浏览器渲染、代理与整站爬取为 Markdown 和 llms.txt

## 适用场景

- 为 RAG 与嵌入管道抓取网页并转成正文 Markdown
- 给编码 agent 装上网页转 Markdown 的 CLI 技能
- 整站爬取生成 llms.txt

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Any HTML to the cleanest Markdown, for humans and AI agents.
> L72: - The snippet runs as-is in Node.js, Cloudflare Workers and browsers: the library uses no Node.js
> L129: |**CLI** — `webforai-cli`|`npx webforai-cli <url>`|The shell, scripts and AI agents (it ships an Agent Skill). CLI

## 星数曲线

```mermaid
xychart-beta
    title "inaridiy/webforai 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-27", "2026-12-07"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-02 81 → 2026-12-07 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a1108eb74866` · [字段定义](../../DATASET.md)*
