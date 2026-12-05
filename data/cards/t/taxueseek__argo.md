# taxueseek/argo

⭐ 291 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/taxueseek/argo) · 个人维护 · 中文 README

**为 AI agent 提供多引擎搜索与证据核验的本地工具**

Argo 是面向 AI agent 的本地+网络搜索、网页抓取与证据核验引擎：按查询的领域与语言路由到 300+ 来源（学术、财经、代码、新闻），无 API key 时回退到免 key 引擎，可选 key（DeepSeek/Tavily/Exa 等）增强。通过 RRF 融合与全文抓取评分做事实核验（--verify/--numverify），输出面向 agent 上下文的紧凑格式（--yaml/--agent）。以 MCP server、Skill、CLI 三种方式运行于 Claude Code、Codex、Cursor 等 host，附浏览器 Workbench UI。需 Python 3.9+ 与 Node.js 18+。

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

- 跨 300+ 来源、18 种语言的查询路由与 RRF 多引擎融合
- 全文抓取的证据核验（--verify/--numverify 数值交叉校验）
- 免 key 回退引擎，可选 API key 自动跳过
- 19 个 MCP 工具 + Skill + CLI 三种接入方式

## 适用场景

- 让 Claude Code/Cursor 等 agent 联网搜索并核验来源
- 生成带引用清单的深度研究报告（deep research）
- 检索本地笔记与代码（local-seek）
- 无 API key 的低成本高频 agent 查询

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L141: ### 19 MCP Tools

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 197 --> 299
    line [220, 205, 236, 242, 255, 259, 260, 264, 266, 269, 270, 271, 281, 283, 284, 285, 286, 287, 291, 291]
```

2026-11-02 220 → 2026-12-05 291（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6bfd2a049611` · [字段定义](../../DATASET.md)*
