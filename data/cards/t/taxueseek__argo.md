# taxueseek/argo

⭐ 287 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**为 AI agent 提供多引擎搜索、深度研究与证据核验的本地引擎**

面向 AI agent 的本地+网页搜索引擎与证据核验工具，覆盖数百来源与 18 种语言，通过 MCP/CLI/Skill 接入 Claude Code、Cursor、DeepSeek Harness 等 agent 宿主。按查询领域与语言路由到学术、金融、代码等来源，无 API key 时回退到免密引擎；通过抓取全文与数值交叉核对做事实核验，输出紧凑的 agent 格式以减少 token。另含本地文件/代码检索（BM25F+FTS5）、深度研究 dossier 生成及浏览器版 Workbench UI。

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

- 跨数百来源的领域+语言路由与 RRF 多引擎融合
- 全文抓取核验（--verify/--numverify）与证据评分
- 无 key 免费回退引擎 + 可选 BYOK 引擎
- 19 个 MCP 工具与 3 个 Skill，含本地笔记/代码检索

## 适用场景

- 让 Claude Code/Cursor 等 agent 具备可核验的联网搜索能力
- 生成带引用与质量门控的深度研究 dossier
- 在本地笔记、markdown 和代码中做混合检索
- 金融/学术/法律场景的多来源取证与数值核对

## 场景标签

`语义搜索` `科研工具` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L141: ### 19 MCP Tools

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30"]
    y-axis "stars" 197 --> 295
    line [208, 212, 215, 217, 219, 220, 205, 236, 242, 255, 259, 260, 264, 266, 269, 270, 271, 281, 283, 284, 285, 286, 287]
```

2026-10-28 208 → 2026-11-30 287（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `4c63066fae5e` · [字段定义](../../DATASET.md)*
