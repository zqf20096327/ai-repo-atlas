# taxueseek/argo

⭐ 294 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**为 AI agent 提供多引擎搜索与证据核验的工具**

Argo 是面向 AI agent 的本地+网页搜索、网页抓取与证据核验引擎，运行于 Claude Code、Codex、Cursor、DSH 等 MCP/CLI/Skill 宿主环境中。按查询的领域与语言路由到数百个来源（学术、金融、代码、新闻），API key 缺失时回退到免 key 引擎；对候选结果按来源权威性与全文可读密度评分，支持 --verify 抓取原文与 --numverify 数值交叉核对。提供 3 个 Skill、19 个 MCP 工具与浏览器 Workbench。需 Python 3.9+ 与 Node.js 18+。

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

- 免 key 引擎回退，API key 可选自动跳过
- 按领域（学术/金融/代码/AI 搜索）与 18 种语言做查询路由
- --verify 全文抓取评分与 --numverify 数值交叉核对
- 19 个 MCP 工具与 agent 紧凑输出（--yaml/--agent）

## 适用场景

- 让 Claude Code/Cursor 里的 agent 调用多引擎搜索并核验事实
- 生成带来源与质量门控的深度研究 dossier
- 搜索本地笔记、markdown 与代码（local-seek）

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 268 --> 297
    line [270, 271, 281, 283, 284, 285, 286, 287, 291, 292, 293, 294, 293, 295]
```

2026-11-18 270 → 2026-12-17 295（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e67b58c29595` · [字段定义](../../DATASET.md)*
