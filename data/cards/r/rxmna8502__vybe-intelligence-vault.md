# rxmna8502/vybe-intelligence-vault

⭐ 27 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rxmna8502/vybe-intelligence-vault) · [官网](https://rxmna8502.github.io/vybe-intelligence-vault/) · 个人维护

**AI 工程知识的自更新索引库：给开发者提供经验证的 agent/RAG/MCP 资源**

以数据仓库形式维护的 AI 工程知识索引：收录的 Markdown 节点须经 JSON Schema 2020-12 校验门（严格 frontmatter、规范标识、去重哈希、可复现性检查），按 AI Agents、RAG、模型发布、工具与研究五类组织，每 4 小时通过增量采集生成版本化 release。配套 `npx vybe-vault sync` CLI 可将 300 条堆栈规则注入 `.cursorrules`/`AGENT.md` 等文件，并提供连接 Claude Desktop、Cursor、Windsurf 的 MCP 服务器与 Web 浏览界面。仓库本身只存数据与蓝图，采集与校验核心在另一个仓库 `vybe-engine`。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Schema 门（JSON Schema 2020-12 + Pydantic v2）强制校验每个节点
- SHA-256 内容哈希去重：51,061 个原始文件收敛为 50,924 个规范节点
- `npx vybe-vault sync` 将规则注入 .cursorrules/AGENT.md/.windsurfrules
- 零克隆 MCP 集成与 SQLite FTS5 全文检索（bm25 排序）

## 适用场景

- 为 IDE 或 agent 提供经过校验的 AI 架构知识索引
- 按分类查找 agent、RAG、MCP 工具与前沿研究资料
- 提交自建的 AI 库/论文/工具进入自动化校验的索引流程

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L4: ### *Schema-Gated AI Intelligence Index, Live Agent Memory & Canonical Knowledge Graph*
> L6:  A living, self-updating intelligence vault indexing verified AI Agents, RAG Architectures, MCP Tooling, Open-Weight
> L41: 1. **`vybe-intelligence-vault` (This Repository — Pure Data & Blueprints):** Holds canonical, human-readable Markdo

## 星数曲线

```mermaid
xychart-beta
    title "rxmna8502/vybe-intelligence-vault 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-15", "2026-12-25", "2026-12-29"]
    y-axis "stars" 22 --> 28
    line [23, 25, 26, 27, 27]
```

2026-11-30 23 → 2026-12-29 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fa058244eaa5` · [字段定义](../../DATASET.md)*
