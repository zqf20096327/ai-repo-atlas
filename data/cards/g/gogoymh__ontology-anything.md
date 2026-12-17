# gogoymh/ontology-anything

⭐ 1,159 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**把文本/文档/音视频等数据转为带出处的本体知识图谱**

无状态 Rust 微服务，以 CLI、HTTP 与 gRPC 三种形态运行：将文本、PDF、Office、HWP、图像、音频、视频等格式经 magic-byte 路由到预处理管线，按用户 schema（strict/hybrid/auto/open 四种模式）抽取实体与关系，每条事实保留字符偏移、页码、单元格、帧索引、时间戳等出处；Rust 解析器与符号校验在零模型调用下处理表格与陈述句，模型产出的事实须在引用源中找到否则进入 held。输出支持 property_graph、JSON-LD、Neo4j CSV、GraphML、Mermaid 等格式，可用 Agent Skills 格式安装到多种编码 agent。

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

- 支持文本/PDF/Office/HWP/图像/音频/视频等多格式单一端点抽取
- 每条实体与关系带字符偏移、页码、单元格、时间戳等出处
- 证据校验：模型事实须在源文引用中命中，否则进入 held 并给出原因
- 17 条内置管线可经 --strategy 一键替换为自定义算法

## 适用场景

- 把散落在文档、聊天记录、日历中的事实汇成可查询的知识图谱
- 为 RAG 与 agent 长期记忆提供带引用的结构化上下文
- 离线零模型调用地解析 CSV/JSON/XML 等结构化文件
- 把本体抽取能力以 skill 形式接入 Claude Code、Cursor 等 agent

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L34: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll
> L52: |**One endpoint for documents and media**|Upload text, PDF, Word, PowerPoint, Excel, Hancom HWP and HWPX, OpenDocum

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 54 --> 1011
    line [133, 407, 554, 662, 932]
```

2026-12-13 133 → 2026-12-17 932（+799）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `247c2a48a1fa` · [字段定义](../../DATASET.md)*
