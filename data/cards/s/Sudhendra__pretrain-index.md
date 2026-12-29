# Sudhendra/pretrain-index

⭐ 1,824 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrainindex.org) · 个人维护

**面向 agent 的预训练技术知识库与轻量图（360 条规格）**

Markdown 优先的基础模型预训练技术索引与轻量图：收录 360 条技术规格、1,480 条类型化边、25 个前沿实验室档案、39 条端到端配方与 1,121 条经活体验证的一手来源，覆盖 8 大支柱、9 种模态与各规模区间。通过 SQLite FTS5 提供静态 JSON/JSONL、REST API、Scalar 文档、本地 CLI 及 stdio/远程 HTTP 双模式 MCP server（15 个只读工具）。声明分 T1–T5 证据等级，所有条目强制标注 source_url 与 locator。需 Node.js 22.12+，可部署至 Cloudflare Pages/Workers。面向从事预训练研究与工程实践者及 AI agent 检索使用。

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

- 360 条技术规格全部引用可验证一手文献，观察值经 schema 强制溯源
- T1–T5 证据等级区分复现消融与从业者经验
- MCP server 提供 15 个只读工具，支持 stdio 与远程 Streamable HTTP
- 四类 YAML 边表编译为 SQLite + graph.json，支持栈冲突检查与谱系追踪

## 适用场景

- 检索某模态/规模区间下可用的预训练技术及其消融证据
- 让 MCP 客户端查询技术栈冲突与谱系
- 排查训练症状（如 loss spike）时查诊断 playbook
- 查阅各前沿实验室的加速器集群与互连拓扑资料

## 场景标签

`科研工具` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L26: - **Primary sources only:** Every technique (`360/360`), frontier lab dossier (`25/25`), and composed recipe cites 
> L38: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,

## 星数曲线

```mermaid
xychart-beta
    title "Sudhendra/pretrain-index 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 336 --> 1959
    line [471, 1623, 1729, 1767, 1794, 1808, 1817, 1824, 1824]
```

2026-12-21 471 → 2026-12-29 1,824（+1,353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52e5d7ab6824` · [字段定义](../../DATASET.md)*
