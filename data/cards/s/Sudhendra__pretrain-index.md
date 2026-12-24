# Sudhendra/pretrain-index

⭐ 1,767 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrainindex.org) · 个人维护

**面向 agent 的基础模型预训练技术知识库与轻量图谱**

以 Markdown 为核心的基础模型预训练技术索引库，收录约 360 份技术规范、1480 条类型化图谱边、25 个前沿实验室档案、39 条端到端配方、14 份工程排障手册与 1119 条经在线验证的一手来源。每条声明按 T1–T5 认知层级标注证据强度，来源需含 source_url 与 locator。提供 SQLite REST API、Scalar 文档、本地 CLI 与 MCP 服务器（stdio 与远程 HTTP，15 个只读工具）。运行需 Node.js 22.12+，可部署至 Cloudflare Pages/Workers，内容以 CC0 1.0 发布。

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

- 360 份技术规范，每条声明标注 T1–T5 证据层级
- 四类类型化边编译为 SQLite + graph.json，支持栈冲突检查与谱系追溯
- MCP 服务器暴露 15 个只读工具与 3 个资源，支持 stdio 与远程 HTTP
- 可编译为单一边缘包部署至 Cloudflare Pages/Workers

## 适用场景

- 实现训练栈前查询技术间的冲突与协同关系
- 通过 MCP 客户端让 agent 检索预训练技术条目
- 训练出现症状时按排障手册定位问题
- 引用配方了解从 Transformer 到近期模型的端到端训练栈

## 场景标签

`知识图谱` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L35: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,
> L60: Exposes **15 read-only tools** (`get_manifest`, `search_techniques`, `recommend_for_setup`, `get_technique`, `get_t

## 星数曲线

```mermaid
xychart-beta
    title "Sudhendra/pretrain-index 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 342 --> 1896
    line [471, 1623, 1729, 1767]
```

2026-12-21 471 → 2026-12-24 1,767（+1,296）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1844245ea3a5` · [字段定义](../../DATASET.md)*
