# mareasw/ontoskills

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mareasw/ontoskills) · [官网](https://ontoskills.sh) · 组织维护 · 中文 README

**把技能与文档编译成确定性可查询知识库的 agent 工具链**

由三个组件构成的工具链：OntoCore（Python 编译器）将 SKILL.md 编译为带 SHACL 校验的 OWL 2 本体、将文档文件夹编译为带逐字引用与定位器的 claim graph；OntoMCP（Rust）作为本地 MCP 服务器以固定工具面（skill/skill_query/graph/documents_ask 等）供 agent 查询内存 SPARQL 图；OntoStore 提供版本化技能注册表。查询阶段不调用生成式模型或付费 API，答案确定且带引用；编译自有技能需 OpenAI 兼容 API key。检索默认 BM25，可选本地 MiniLM 混合排序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md → OWL 2 本体编译，SHACL 门控校验
- 文档编译为带逐字引用与定位器的原子 claim，确定性验证器逐条把关（ok/weak/no）
- 本地 MCP 服务器提供固定工具面，查询时不调用生成式模型与付费 API
- BM25 检索，可选本地 MiniLM 混合排序（RRF），完全离线可用

## 适用场景

- 让 agent 通过 MCP 精确查询编译后的技能与文档知识
- 把大量技能/文档文件夹压成结构化知识库，避免上下文溢出
- 需要答案可溯源、可复现的企业知识场景

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: OntoSkills compiles natural-language knowledge into **validated, queryable artifacts** that AI agents consult deter
> L34: A local MCP runtime, **OntoMCP**, serves both to the agent through a small, fixed tool surface. At query time no ge
> L79: |**OntoMCP**|Rust|Local MCP server: `skill` / `skill_query` / `graph` / `graph_query` for compiled skills and `docu

## 星数曲线

```mermaid
xychart-beta
    title "mareasw/ontoskills 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-27 23 → 2026-12-26 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `38b632ae3274` · [字段定义](../../DATASET.md)*
