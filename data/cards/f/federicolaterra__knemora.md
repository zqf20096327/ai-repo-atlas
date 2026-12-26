# federicolaterra/knemora

⭐ 27 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/federicolaterra/knemora) · [官网](https://knemora.space) · 个人维护

**本地优先的 AI 第二大脑：把文档编译成知识图谱并带引用作答**

macOS Apple Silicon 上的本地知识库应用：摄取 PDF/TXT/Markdown/DOCX/CSV/XLSX，保留不可变原件与 claim 级溯源，编译为便携 Markdown Wiki 与原生知识图谱，再通过本地 llama.cpp 运行的 GGUF 模型（默认 Qwen3-8B Q3_K_M）回答带引用的问题。搜索采用 BM25 与有界图导航，不强制向量栈；提供 SQLite 快照加 Wiki 的可移植备份、卸载确认守卫。当前仅支持 Metal，Windows/Linux/Intel 适配器尚在计划中，处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文档摄取保留不可变原件与 claim 级溯源
- 生成便携 Markdown Wiki 与原生知识图谱
- 本地 llama.cpp 推理，无托管 API/向量库/遥测
- Wiki/Direct 双聊天模式，答案可回链证据

## 适用场景

- 把公司文档变成可检索、带引用的问答知识库
- 在本地离线管理个人资料并构建知识图谱
- 用合成示例数据先体验再上传私人文档
- 对结构化数据做确定性过滤与统计（Polars 白名单操作）

## 场景标签

`知识库管理` `知识图谱` `文档问答` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L18: Turn documents and data into an organized, searchable, connected knowledge base. Knemora builds a
> L41: Private inference runs locally through llama.cpp. No hosted LLM API, vector database, licensing
> L182: - AI (SI) Chat with Wiki and Direct response modes plus model-supported Fast and Deep controls.

## 星数曲线

```mermaid
xychart-beta
    title "federicolaterra/knemora 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 26, 28, 27, 27]
```

2026-11-27 21 → 2026-12-26 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1c571a68e7b4` · [字段定义](../../DATASET.md)*
