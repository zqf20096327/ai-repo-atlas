# gogoymh/ontology-anything

⭐ 2,002 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**把任意数据转成带出处的本体知识图谱的无状态 Rust 引擎**

提供 CLI、HTTP 与 gRPC 三种入口，读取文件/文件夹/URL，按用户 schema 抽取实体与关系，每条事实保留出处（PDF 页码、单元格、行号、视频帧、音频时间戳等）。表格、JSON、代码、聊天记录等由 Rust 自身零模型调用读取；文本、图像、音视频走 LLM，且仅在源文件中找到引文的事实才保留，其余进入 held 列表。输出支持 JSON-LD、Turtle、Neo4j、GraphML、Mermaid 等格式。安装需 Rust 工具链或下载二进制，视频处理需 PATH 中有 ffmpeg。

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

- 每条实体与关系保留源出处（页码/行号/时间戳等）
- 未被源文件支持的事实进入 held 并给出原因，基准上 2,757 条输出事实 0 条无依据
- 输入、算法（17 种内置策略）、输出格式三部分可各自替换
- 支持 Ollama/vLLM/LM Studio/llama.cpp 本地运行时与 OpenRouter 托管模型

## 适用场景

- 把文档、表格、音视频批量转成可查询的知识图谱
- 为 RAG 与 agent 记忆提供带出处的事实图
- 离线本地抽取，文档不出本机
- 以 MCP 记录格式把抽取结果接入 agent 流程

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Text, documents, images, audio, and video become schema-grounded entities and relations,
> L52: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll
> L74: |**Proof before output**|A model's fact stays only if Rust finds its quote in the cited source. Anything else goes 

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 20 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 2174
    line [133, 407, 554, 662, 932, 1159, 1237, 1309, 1467, 1739, 1789, 1831, 1867, 1894, 1917, 1932, 1968, 1980, 1989, 1989]
```

2026-12-13 133 → 2027-01-02 1,989（+1,856）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `81ec38fac802` · [字段定义](../../DATASET.md)*
