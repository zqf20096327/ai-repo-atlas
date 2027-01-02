# mareasw/ontoskills

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mareasw/ontoskills) · [官网](https://ontoskills.sh) · 组织维护

**把 SKILL.md 与文档编译成 agent 可确定性查询的知识库**

OntoSkills 将两类输入编译为结构化知识：SKILL.md 编译为带 SHACL 校验的 OWL 2 本体，文档文件夹编译为带逐字引文与定位符的 claim graph。OntoMCP 以本地 MCP 服务器提供固定工具面供 agent 查询，查询时不调用生成模型或付费 API，回答确定性且带引用；可选 --semantic 模式使用本地 MiniLM 编码器。组件含 Python 编译器 OntoCore、Rust MCP 服务器、Node.js CLI 与 GitHub 版本化技能注册表。自编技能编译需 OpenAI 兼容 API key，检索指标未全部通过自设门槛且已如实记录。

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
- 文档编译为逐字引文 + 定位符的原子 claim，由确定性验证器把关（ok/weak/no 判定）
- 查询时不调用生成模型与付费 API，BM25 与可选本地 MiniLM 混合排序
- 跨文档数值冲突以 tension 形式双引用呈现，而非择一

## 适用场景

- 让 agent 以固定工具面确定性查询编译后的技能知识
- 把一批 PDF/DOCX/HTML 文档建成带引用与定位的问答知识库
- 压缩长技能文件的上下文占用，只取回所需知识节点

## 场景标签

`知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L29: OntoSkills compiles natural-language knowledge into **validated, queryable artifacts** that AI agents consult deter
> L34: A local MCP runtime, **OntoMCP**, serves both to the agent through a small, fixed tool surface. At query time no ge
> L79: |**OntoMCP**|Rust|Local MCP server: `skill` / `skill_query` / `graph` / `graph_query` for compiled skills and `docu

## 星数曲线

```mermaid
xychart-beta
    title "mareasw/ontoskills 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-25", "2027-01-02"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-04 23 → 2027-01-02 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `924473163faf` · [字段定义](../../DATASET.md)*
