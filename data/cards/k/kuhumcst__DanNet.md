# kuhumcst/DanNet

⭐ 30 · Clojure · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kuhumcst/DanNet) · [官网](https://wordnet.dk) · 组织维护

**丹麦语 WordNet：多格式词网数据集，支持 RDF 查询与 LLM 接入**

面向丹麦语的 WordNet 数据库项目，以 RDF 为原生表示，提供 Turtle、CSVW、WN-LMF、DMLex 四种格式下载，并附带 COR、DDS、FrameNet 等伴生数据集与 OWL 推理生成的隐含数据。后端为 Apache Jena 三元组库，Web 应用由 Clojure/ClojureScript 实现；提供远程 MCP 服务器（wordnet.dk/mcp）供 Claude 等 AI 工具查询语义关系，支持 SPARQL 查询与在线浏览。自建部署需 Java 与 Clojure CLI，至少 4 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种数据集格式：RDF Turtle、CSV（CSVW）、WN-LMF、DMLex（XML/JSON）
- 提供远程 MCP 服务器供 Claude 等 AI 工具直接查询
- Apache Jena 后端，支持 OWL 推理与 SHACL 校验
- 多个伴生数据集（COR、COR.SEM、DDS、FrameNet、OEWN 扩展）

## 适用场景

- 为丹麦语 NLP 任务下载词网/语义关系数据集
- 通过 Claude Desktop 用自然语言查询丹麦语词义关系
- 在 RDF 图数据库中用 SPARQL 查询链接数据

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: DanNet is a WordNet for the Danish language. DanNet uses RDF as its native representation at the database level, in 
> L90: DanNet can be connected to AI tools like Claude via MCP (Model Context Protocol).
> L112: - **MCP server** — a Python-based MCP server providing LLM access to DanNet

## 星数曲线

```mermaid
xychart-beta
    title "kuhumcst/DanNet 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-23"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-24 29 → 2026-12-23 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ae39a44f3805` · [字段定义](../../DATASET.md)*
