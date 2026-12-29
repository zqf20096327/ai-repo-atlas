# gogoymh/ontology-anything

⭐ 1,932 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**把任意数据转成带出处的本体知识图谱的无状态 Rust CLI/服务**

单一无状态 Rust 微服务，读取文本、PDF、Office、HWP、图片、音视频等文件，按用户 schema 抽取实体与关系并保留每条事实的来源（页码、单元格、时间戳等）。表格、代码、日志等由 Rust 直接解析、零模型调用；文本与媒体送 LLM，且仅保留能在原文中找到引文的模型输出，其余进入 held 并给出原因。提供 CLI、HTTP（:8080）与 gRPC（:50051）接口，输出 JSON/JSON-LD/Turtle/Neo4j/GraphML/Mermaid/MCP 记录，cargo 或 Docker 安装。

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

- 零模型调用路径：Rust 自读表格、嵌套 JSON、Parquet、代码、日历、媒体标签
- 证据校验：模型事实须在源文中找到引文才输出，未支持的进入 held 并说明原因
- 每个实体与关系携带出处：PDF 页、单元格、JSON Pointer、视频帧、音频时间戳
- 输入、算法（17 种策略）、输出格式三部分可独立替换

## 适用场景

- 把文档与媒体整理成可查询的知识图谱供 RAG 使用
- 为 AI agent 构建带引用出处的记忆库
- 本地模型环境下离线抽取结构化数据，数据不出本机

## 场景标签

`知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L52: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll
> L74: |**Proof before output**|A model's fact stays only if Rust finds its quote in the cited source. Anything else goes 
> L77: |**Runs on your machine**|Point `--base-url` at Ollama, vLLM, LM Studio or any OpenAI-compatible server and extract

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 17 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 2111
    line [133, 407, 554, 662, 932, 1159, 1237, 1309, 1467, 1739, 1789, 1831, 1867, 1894, 1917, 1932, 1932]
```

2026-12-13 133 → 2026-12-29 1,932（+1,799）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `120c69c6b7bd` · [字段定义](../../DATASET.md)*
