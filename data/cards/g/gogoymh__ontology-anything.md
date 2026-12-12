# gogoymh/ontology-anything

⭐ 133 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**把任意数据转成带溯源本体/知识图谱的无状态 Rust 引擎**

一个无状态 Rust 微服务/CLI：把文本、PDF、Office、HWP、EPUB、聊天导出、代码、日历、图片、音视频统一抽取为 schema 约束的实体与关系，每条事实带字符偏移、页码、时间戳等溯源。Rust 解析器零模型调用处理表格与声明句，模型产出的事实须经引用核验，未通过进入 held。支持 HTTP/gRPC 服务、同步与异步 Job API、17 条内置策略管线可替换、多种图格式输出（property_graph/json_ld/neo4j_csv 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态输入统一走一个 HTTP/gRPC 端点，magic-byte 路由预处理
- 每条实体/关系保留来源溯源（页、slide、单元格、时间戳等）
- Rust 符号校验核验模型事实，未证实条目进 held 并给原因
- 算法与输出格式均可一个 flag 替换，支持 17 条内置管线

## 适用场景

- 把散落的文档/录音/视频整合进可查询的知识图谱
- 为 RAG 提供带出处的结构化上下文
- 作为 agent 的长期记忆存储并经 MCP 供其读取

## 场景标签

`知识图谱` `文档解析` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L33: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll
> L39: |**One endpoint for documents and media**|Upload text, PDF, Word, PowerPoint, Excel, Hancom HWP and HWPX, OpenDocum
> L42: |**Proof before output**|Rust parsers and a schema-compiled symbolic pass handle tables and plain declarative sente


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `66601e774806` · [字段定义](../../DATASET.md)*
