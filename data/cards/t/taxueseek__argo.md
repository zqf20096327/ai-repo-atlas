# taxueseek/argo

⭐ 297 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/taxueseek/argo) · 个人维护 · 中文 README

**为 AI agent 提供多引擎搜索与证据核验的工具**

Argo 是面向 AI agent 的本地+网页搜索、网页抓取与证据核验引擎，通过 MCP、CLI 与 Skill 三种形式在 Claude Code、Codex、Cursor 等宿主中运行。按查询的领域与语言路由到学术、金融、代码等数百个来源，支持 18 种语言；无 API key 时自动回退到免密钥引擎。内置 argo-rank 排序库做 RRF 融合与全页文本证据评分，输出面向 agent 上下文的紧凑格式，并提供 fast/auto/deep/budget 四种预算模式。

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

- 跨数百来源、18 种语言的查询域路由与多引擎 RRF 融合
- 全页抓取的证据核验（--verify / --numverify）与可信度评分
- 免密钥引擎回退，API key 均为可选
- 提供 15 个 MCP 工具与 argo/argo-wide-research/local-seek 三个 Skill

## 适用场景

- 让 agent 的搜索结果附带来源全文与可信度评分
- 无 API key 环境下为零成本高频查询做检索
- 生成带来源清单与质量门控的深度研究档案
- 本地笔记、Markdown 与代码的混合检索

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L82: - Requires **Python 3.9+** (`pip install pyyaml`) and **Node.js 18+** (for `npx`).

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 284 --> 298
    line [285, 286, 287, 291, 292, 293, 294, 293, 295, 294, 295, 296, 297]
```

2026-11-23 285 → 2026-12-22 297（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `bcc2b6041612` · [字段定义](../../DATASET.md)*
