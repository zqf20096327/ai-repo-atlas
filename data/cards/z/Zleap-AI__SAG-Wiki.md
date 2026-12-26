# Zleap-AI/SAG-Wiki

⭐ 2,262 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Zleap-AI/SAG-Wiki) · [官网](https://sag.wiki) · 组织维护 · 中文 README

**本地优先的个人知识库，为人和 agent 提供快速索引与检索**

桌面端本地知识管理平台：聚合本地文件（PDF/Office/Markdown/代码）、Notion/飞书/语雀等在线文档、RSS 订阅、浏览器剪藏以及 Claude Code/Codex 等 agent 对话记录，支持全文索引、离线快速搜索、Markdown 编辑与摘录、带编号引用的 AI 回答、定时摘要任务和站点发布。索引与快速搜索无需模型与 API key；深度搜索与 AI 写作需配置模型。检索基于 Zleap 团队的 SAG2 方法（有 arXiv 论文）。提供 macOS/Windows 安装包、npm CLI、MCP/HTTP API 与 Linux Web 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地全文索引与离线搜索，无需 embeddings、LLM 调用或 API key
- SAG2 深度检索：从一份文档提取线索定位其他文档证据，带引用
- 聚合文件、在线文档、RSS、agent 聊天等多种数据源
- SAG Skill 与 CLI/MCP/HTTP API 供 Claude Code/Codex/OpenCode 等 agent 检索文档

## 适用场景

- 把研究报告、项目文档、网页订阅汇总到本地一并搜索
- 对多个本地来源提问并获得带引用的 AI 回答
- 定时生成订阅内容的摘要/周报并发布为站点
- 让 Claude Code/Codex 等 agent 通过 Skill 查询本地知识库

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L14:  A free, open-source platform for managing knowledge locally
> L26: **No model fees for local indexing.** SAG Wiki builds a full-text index without embeddings or LLM calls. Search fil
> L163: |Deep search, AI answers and scheduled writing|Uses your configured models. Cloud providers receive relevant queri

## 星数曲线

```mermaid
xychart-beta
    title "Zleap-AI/SAG-Wiki 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1642 --> 2318
    line [1698, 1713, 1721, 1732, 1753, 1767, 1773, 1783, 1785, 1794, 1802, 1962, 2024, 2050, 2072, 2102, 2147, 2153, 2184, 2192, 2197, 2206, 2220, 2229, 2240, 2253, 2262]
```

2026-11-27 1,698 → 2026-12-26 2,262（+564）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `51e3238452df` · [字段定义](../../DATASET.md)*
