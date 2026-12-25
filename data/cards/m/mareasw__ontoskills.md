# mareasw/ontoskills

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mareasw/ontoskills) · [官网](https://ontoskills.sh) · 组织维护 · 中文 README

**把 SKILL.md 与文档编译为可确定性查询的 OWL 2 本体的 agent 知识工具**

由编译器 OntoCore、本地 MCP 服务器 OntoMCP（Rust）与 Node.js CLI 组成：将 SKILL.md 编译为经 SHACL 校验的 OWL 2 本体，将文档文件夹编译为带逐字引文与定位器的原子声明图，通过内存 SPARQL 图以固定工具面（skill/graph/documents 系列工具）供 agent 查询。查询时不调用模型，答案确定性且带引用；编译自身技能需 OpenAI 兼容的 API key。提供预置六文档演示知识库可在无 key 下试用，附 BM25/混合检索的基准测量记录。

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

- SKILL.md → SHACL 校验的 OWL 2 本体，支持内存图上 SPARQL 查询
- 文档编译为带逐字引文与定位器的声明图，确定性校验器输出 weak/no 判定
- OntoMCP 本地 MCP 服务器提供固定工具面，查询时零 token 调用
- 声明检索基准结果（含未达标记录）公开于 RESULTS.md

## 适用场景

- 让 agent 通过 MCP 工具确定性地查询编译后的技能知识
- 把一批文档编译为带引用的可追溯知识库
- 用小模型按需查询技能片段，避免整文件上下文溢出

## 场景标签

`知识图谱` `Agent 记忆` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L34: A local MCP runtime, **OntoMCP**, serves both to the agent through a small, fixed tool surface. At query time no mo
> L78: |**OntoCore**|Python|Neuro-symbolic compiler: SKILL.md → OWL 2 ontology; document folders → claim graph|
> L79: |**OntoMCP**|Rust|Local MCP server: `skill` / `skill_query` / `graph` / `graph_query` for compiled skills and `docu

## 星数曲线

```mermaid
xychart-beta
    title "mareasw/ontoskills 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25]
```

2026-11-26 23 → 2026-12-25 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c187a2df3ae7` · [字段定义](../../DATASET.md)*
