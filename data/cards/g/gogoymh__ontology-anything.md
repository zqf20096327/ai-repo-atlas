# gogoymh/ontology-anything

⭐ 1,467 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/gogoymh/ontology-anything) · [官网](https://goyodrive.com/) · 个人维护

**把各类数据转成带出处本体的无状态 Rust 引擎**

单一无状态 Rust 微服务，读取文本、PDF、Office、HWP、图像、音视频等输入，按用户 schema 抽取实体与关系，并为每条事实保留出处（页码、单元格、时间戳等）；LLM 产出的事实需经 Rust 在源文中找到引文才保留，否则进入 held 队列。支持 17 种内置抽取策略、自定义插件脚本、7 种图输出格式，可经 CLI、HTTP 或 gRPC 使用，并可向编码 agent 安装技能。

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

- 每条实体与关系保留源出处：PDF 页、单元格、视频帧、音频时间戳
- 证据校验：LLM 事实仅在源文中找到引文才输出，其余进入 held
- 无需模型即读取表格、JSON/YAML/XML、代码、聊天、日历与媒体标签
- 输入、算法、输出格式三者可独立替换；--base-url 可指向本地推理服务器

## 适用场景

- 把文档、聊天记录与音视频批量抽取为知识图谱供 agent 查询
- 为 RAG 提供带出处校验的结构化上下文
- 在本地离线环境下做无 API key 的数据抽取
- 给编码 agent 安装技能后用自然语言请求生成图谱

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: Reads what it can with zero model calls, sends the rest to an LLM, and keeps only the facts it finds in the source.
> L52: An ontology gives a domain one shared model: what kinds of things exist, how they relate, and which rules they foll
> L74: |**Proof before output**|A model's fact stays only if Rust finds its quote in the cited source. Anything else goes 

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/ontology-anything 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 1600
    line [133, 407, 554, 662, 932, 1159, 1237, 1309, 1467]
```

2026-12-13 133 → 2026-12-21 1,467（+1,334）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `439cce06596f` · [字段定义](../../DATASET.md)*
