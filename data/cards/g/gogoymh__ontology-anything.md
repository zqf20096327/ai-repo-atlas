# gogoymh/ontology-anything

⭐ 1,159 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**给开发者用：把任意数据转成带出处校验的本体知识图谱**

无状态的 Rust 微服务/CLI：读取文件、文件夹或 URL，按用户 schema 抽取实体与关系，每条事实附带出处（页码、单元格、时间戳等），未被原文支持的引用进入 held 列表并给出理由。表格、代码、聊天记录等格式零模型调用即可离线读取；散文、图像、音视频走 LLM 或本地模型，支持 17 种策略与多种校验器，输出 property_graph、JSON-LD、neo4j_csv、GraphML、Mermaid 等格式。提供 HTTP（:8080）与 gRPC（:50051）服务、512 MB 异步任务，以及面向 Claude Code 等 agent 的 skill 安装。基准显示自定义 schema 下关系 F1 降至 0.25–0.30。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条事实带源内出处（页/单元格/时间戳），不支持的引用进 held 并附理由
- 表格、代码、聊天等格式零模型调用离线抽取，其余交本地或 OpenRouter 模型
- 支持 LinkML、OWL、SHACL、Neo4j OGS 等 schema 输入与 7 种输出格式
- HTTP 与 gRPC 服务端点，以及可安装到多种 agent 的 skill

## 适用场景

- 把团队文档、邮件、聊天导出合并成一张可查询的知识图谱
- 为 RAG 或 agent 记忆提供带出处的实体关系数据
- 用 Neo4j CSV 直接导入图数据库
- 校验自有 schema 下抽取事实的可靠性与损失报告

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: ### Turn any data into a verified ontology
> L8: with provenance for every fact, from one stateless Rust microservice.
> L32: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 31 --> 1261
    line [133, 407, 554, 662, 932, 1159]
```

2026-12-13 133 → 2026-12-18 1,159（+1,026）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `194ba6ad7e49` · [字段定义](../../DATASET.md)*
