# gogoymh/ontology-anything

⭐ 1,739 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**把任意数据文件转成带出处的本体知识图谱的 Rust 引擎**

无状态的 Rust 微服务（CLI、HTTP、gRPC 三种形态），读取文本、PDF、Office/HWP、表格、代码、聊天导出、图像、音频和视频，按用户提供的 schema 抽取实体与关系，并为每条事实保留出处（页码、单元格、行号、时间戳等）。Rust 本身读取表格与结构化数据时不调用模型；散文、图像、音视频送入 LLM，且仅保留能在原文中找到引文的事实，其余进入 held。支持 17 种内置策略与自定义脚本插件，输出 JSON-LD、Turtle、Neo4j、GraphML、Mermaid 等 7 种格式，并提供给编码 agent 使用的 skill 安装命令。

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

- 每条事实带出处，模型事实仅在原文找到引文才保留，其余进 held
- 表格/代码/聊天等由 Rust 零模型调用读取，无 schema 时可自动归纳
- 输入、算法、输出格式三者可独立替换，支持任意语言的自定义策略脚本
- BLAKE3 缓存响应重复请求，支持异步大文件与 429 限流

## 适用场景

- 把文档、聊天记录和媒体批量转成可查询的知识图谱
- 为 agent 提供 grounded RAG 上下文与记忆存储
- 本地离线环境（Ollama/vLLM）下抽取实体关系，数据不出机器

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Text, documents, images, audio, and video become schema-grounded entities and relations,
> L9: Reads what it can with zero model calls, sends the rest to an LLM, and keeps only the facts it finds in the source.
> L52: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 1899
    line [133, 407, 554, 662, 932, 1159, 1237, 1309, 1467, 1739]
```

2026-12-13 133 → 2026-12-22 1,739（+1,606）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `24f146e0cfdd` · [字段定义](../../DATASET.md)*
