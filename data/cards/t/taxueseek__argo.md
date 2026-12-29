# taxueseek/argo

⭐ 309 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**为 AI agent 提供多引擎搜索、抓取与证据核查的工具**

面向 AI agent 的开源搜索与证据核查引擎，聚合数百个网络来源、覆盖 18 种语言，并支持本地文件与代码搜索（local-seek）。无 API key 时自动回退到免密钥引擎，可选 key（DeepSeek、腾讯元宝、Tavily、Exa 等）按需启用。提供 15 个 MCP 工具与 CLI，输出紧凑的 agent 格式以减少 token 消耗；内置 --verify/--numverify 抓取全文并对事实与数字做交叉核验，配合 RRF 融合、域名与语言路由、SSRF 防护与提示注入隔离等安全默认项。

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

- 15 个 MCP 工具与 CLI 双入口，--yaml/--agent 紧凑输出降低 token 消耗
- 免密钥引擎回退 + 可选 BYOK（DeepSeek/元宝/Metaso/Bocha/Tavily/Exa）
- --verify/--numverify 全文抓取与数字交叉核验的证据评分流水线
- 按学术/金融/代码/通用域的路由分发与早停机制

## 适用场景

- 让 Claude Code/Cursor 等 agent 客户端获得多来源网络搜索能力
- 为研究报告生成带来源引用的 dossier（argo research --depth deep）
- 搜索本地笔记、markdown 与代码库（local-seek）
- 对检索到的价格、财务与日期做数字交叉核验

## 场景标签

`语义搜索` `网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L168: `argo_search`, `argo_local_search`, `argo_local_read`, `argo_recompute`, `argo_research`, `argo_evidence`, `argo_c

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 285 --> 311
    line [287, 291, 292, 293, 294, 293, 295, 294, 295, 296, 297, 298, 299, 309, 309]
```

2026-11-30 287 → 2026-12-29 309（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f1d5ec774546` · [字段定义](../../DATASET.md)*
