# Sudhendra/pretrain-index

⭐ 1,767 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrainindex.org) · 个人维护

**面向 agent 的预训练技术知识库与轻量图，354 条规范**

以 Markdown 为核心的基础模型预训练技术索引与轻量图知识库：收录 354 条一手来源技术规范、1,450 条类型化图谱边、24 个前沿实验室档案（含加速器集群与互连拓扑）、39 个端到端配方与 1,104 条经核验的一手来源。声明分 T1–T5 认识层级，来源强制 schema 校验出处。提供 SQLite FTS5 REST API、Scalar 文档、CLI 与 MCP 服务器（stdio/HTTP），可部署至 Cloudflare Pages。需 Node.js 22.12+，零原生编译依赖。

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

- 354 条技术规范 + 1,450 条类型化图谱边（synergizes_with/evolved_from/requires/conflicts_with）
- T1–T5 认识层级区分受控消融与实践者经验
- MCP 服务器提供 13 个只读工具（check_stack、trace_lineage、diagnose_symptom 等）
- 1,104 条一手来源经 arXiv API 标题匹配与 DOI 验证

## 适用场景

- 训练前检索某技术在特定参数规模下的已验证结论与陷阱
- 用 check_stack 检查技术组合是否存在冲突
- 通过 MCP 让 AI agent 查询预训练知识与溯源文献

## 场景标签

`科研工具` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L35: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b61cc207b8e` · [字段定义](../../DATASET.md)*
