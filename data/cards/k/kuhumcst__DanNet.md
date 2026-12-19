# kuhumcst/DanNet

⭐ 30 · Clojure · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kuhumcst/DanNet) · [官网](https://wordnet.dk) · 组织维护

**丹麦语 WordNet 数据集，含 Web 浏览与 MCP 接入**

丹麦语 WordNet，以 RDF 为原生表示，支持加载到 Apache Jena 等图数据库并用 SPARQL 查询。同时发布 CSV（CSVW）、WN-LMF、DMLex 等格式，附带 COR、情感数据（DDS）、OEWN 扩展等伴随数据集，并可通过 OWL/RDFS 推理生成隐含三元组。提供 wordnet.dk 在线浏览；通过官方 MCP server（https://wordnet.dk/mcp）可接入 Claude 等 AI 工具查询语义关系。后端为 Clojure + Apache Jena，自建部署需要 Java 与 Clojure CLI，服务器至少 4 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RDF（Turtle）原生格式，兼容 Apache Jena 与 SPARQL 查询
- 多格式发布：CSVW、WN-LMF、DMLex（丹麦语/英语变体）
- 提供 MCP server，可在 Claude Desktop 中直接查询语义关系
- 自定义 SPARQL 函数实现 synset 相似度（path/lch/wup）

## 适用场景

- 为丹麦语 NLP 应用下载词网数据或用 Python wn 库查询
- 把 DanNet 接入 Claude 等工具做词汇语义问答
- 在本地 Jena 中部署 RDF 知识图谱并做 SPARQL/OWL 推理

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: DanNet is a WordNet for the Danish language. DanNet uses RDF as its native representation at both the database level
> L86: DanNet can be connected to AI tools like Claude via MCP (Model Context Protocol).
> L17: |**RDF (Turtle)**|Native representation. Load into any RDF graph database (such as Apache Jena) and query with SPAR

## 星数曲线

```mermaid
xychart-beta
    title "kuhumcst/DanNet 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-20 29 → 2026-12-19 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c8d73c4fe689` · [字段定义](../../DATASET.md)*
