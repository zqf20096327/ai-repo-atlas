# taxueseek/argo

⭐ 291 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/taxueseek/argo) · 个人维护 · 中文 README

**为 AI agent 提供多引擎搜索与证据核验的本地工具**

Argo 是面向 AI agent 的本地+网络搜索、网页抓取与证据核验引擎，通过 Skill/MCP/CLI 三种形式接入 Claude Code、Codex、Cursor、DeepSeek Harness 等宿主。核心机制包括按域名与 18 种语言对查询做路由分发、无 API key 时回退到免 key 引擎、对全文抓取的结果做可信度评分与数值交叉校验。需 Python 3.9+ 与 Node.js 18+；可选 API key 用于提升质量，缺失时自动跳过。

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

- 免费无 key 回退引擎 + BYOK 引擎聚合（DeepSeek、Tavily、Exa 等）
- 查询按学术/金融/代码/通用域名与语言路由，含 early-stop
- --verify 全文抓取评分与 --numverify 数值交叉校验
- 19 个 MCP 工具与本地文件搜索（local-seek）

## 适用场景

- 让编码 agent 在对话中直接搜索网络并核验证据
- 生成交互式的结构化深度研究档案（dossier）
- 检索本地笔记、markdown 与代码库
- 无 API key 环境下的零配置 agent 搜索

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-09"]
    y-axis "stars" 238 --> 295
    line [242, 255, 259, 260, 264, 266, 269, 270, 271, 281, 283, 284, 285, 286, 287, 291, 291]
```

2026-11-10 242 → 2026-12-09 291（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `fb2ff7ba1d54` · [字段定义](../../DATASET.md)*
