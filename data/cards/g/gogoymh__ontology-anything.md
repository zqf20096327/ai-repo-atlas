# gogoymh/ontology-anything

⭐ 932 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**把文本、文档、图像、音视频转成带出处的本体/知识图谱的 Rust 引擎**

一个无状态的 Rust CLI 与微服务：将文本、PDF、Office、HWP、图像、音频、视频等输入解析为 schema 约束的实体与关系，每条事实附出处（字符偏移、页码、时间戳等）。Rust 解析器与符号通道对表格和简单陈述句零模型调用即可抽取；模型产出的事实须经 Rust 证据校验，未通过者落入 held 并附原因。输出格式可切换（property_graph、json-ld、neo4j_csv、mermaid、MCP store 等），AI 后端可换，支持 HTTP/gRPC 服务模式，并安装为 Agent Skills 供各类编码 agent 调用。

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

- 每种模态的每条事实都带出处定位（页码、单元格、帧索引、时间戳）
- 证据校验通过的事实才输出，未通过者落入 held 并附原因
- 17 条内置抽取管线可一键切换，也支持自写算法文件接入
- 输入文件经 magic-byte 检测路由到 Rust 原生预处理器

## 适用场景

- 把散落在文档、聊天记录、音视频里的信息汇入统一知识图谱
- 为 RAG 与 agent 长期记忆提供带引用来源的结构化上下文
- 批量抽取目录下的混合文件并保留逐条出处
- 用自有 schema 约束抽取结果并做证据校验

## 场景标签

`知识图谱` `文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Text, documents, images, audio, and video become schema-grounded entities and relations,
> L55: |**Proof before output**|Rust parsers and a schema-compiled symbolic pass handle tables and plain declarative sente
> L61: |**No model lock-in**|Swap AI backends with `ModelProvider` (OpenRouter included, with native `decide()` logprob sc

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 81 --> 714
    line [133, 407, 554, 662]
```

2026-12-13 133 → 2026-12-16 662（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f923a348a5a5` · [字段定义](../../DATASET.md)*
