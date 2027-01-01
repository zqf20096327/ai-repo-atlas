# robert-mcdermott/ai-knowledge-graph

⭐ 3,160 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/robert-mcdermott/ai-knowledge-graph) · [官网](https://robert-mcdermott.medium.com/from-unstructured-text-to-interactive-knowledge-graphs-using-llms-dd02a1f71cd6) · 个人维护

**将文档转为可探索、可纠错的知识图谱的本地工具**

用自选 LLM 从文档（文本、网页、PDF/DOCX 需额外安装依赖）抽取带来源引用的知识图谱，通过本地 Web 服务或 CLI 生成，支持实体检索、问答（带编号引用）、声明级来源核查（--strict-evidence/--verify）、人工纠错与合并，并可导出为离线 HTML、CSV、GraphML、Cypher 及 Obsidian vault；另提供 graph-mcp 服务器供 Claude Code/Desktop 等客户端检索集合。本地服务无认证，面向个人本地使用；生成会把源文本发送到所配置的模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取的每条声明附来源段落引用并经来源 ID 校验
- 提供声明级复核、人工纠错、合并实体名的 Review 流程
- 支持导出 CSV/GraphML/Cypher/Obsidian 及可离线浏览的 HTML 故事
- graph-mcp MCP 服务器供 Claude Code、Claude Desktop 等接入检索

## 适用场景

- 把一批论文或笔记整理成可检索、可追溯出处的知识图谱
- 向图谱提问并获得带引用编号的答案
- 生成可分享的离线交互式图谱页面

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: Turn documents into a knowledge map you can explore, question, correct, and grow. Use your choice of LLM, keep your 
> L115: Extraction first gives the model labeled passages and then checks its returned source IDs against those passages. 

## 星数曲线

```mermaid
xychart-beta
    title "robert-mcdermott/ai-knowledge-graph 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3143 --> 3161
    line [3145, 3144, 3145, 3144, 3145, 3146, 3147, 3148, 3149, 3150, 3151, 3150, 3153, 3155, 3156, 3159, 3160, 3160]
```

2026-12-03 3,145 → 2027-01-01 3,160（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3dfea0289bef` · [字段定义](../../DATASET.md)*
