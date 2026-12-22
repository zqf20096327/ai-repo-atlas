# Sudhendra/pretrain-index

⭐ 1,623 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrain-index.pages.dev) · 个人维护

**面向 agent 的预训练技术知识库与轻量图谱**

以 Markdown 为核心的基础模型预训练知识索引：收录 354 项技术规范、1,450 条类型化图谱边、24 个前沿实验室档案与 1,104 条经核验的一手文献，按 8 大支柱、9 种模态与规模区间组织。每条声明带 T1–T5 认知分级与强制 source_url 溯源，配 SQLite FTS5 REST API、Scalar 文档、本地 CLI 及 stdio/HTTP 双模式 MCP 服务器（13 个只读工具）。需 Node.js 22.12+，可部署至 Cloudflare Pages/Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 354 项技术规范均引用可公开访问的一手文献，带 T1–T5 认知分级
- 四类 YAML 边表编译为 SQLite 边表与 graph.json，支持冲突检查与谱系追溯
- MCP 服务器提供 13 个只读工具与 3 个资源（stdio 与远程 HTTP）
- 提供 sources 在线核验命令与 npm 分发的本地 CLI

## 适用场景

- 为 AI agent 接入 MCP 查询预训练技术与文献溯源
- 训练前排查技术栈冲突或诊断 loss-spike 等症状
- 按规模区间与模态浏览技术谱系与开源问题清单

## 场景标签

`科研工具` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L35: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,

## 星数曲线

```mermaid
xychart-beta
    title "Sudhendra/pretrain-index 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 356 --> 1738
    line [471, 1623]
```

2026-12-21 471 → 2026-12-22 1,623（+1,152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `191adf62da6e` · [字段定义](../../DATASET.md)*
