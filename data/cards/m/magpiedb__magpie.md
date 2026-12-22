# magpiedb/magpie

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/magpiedb/magpie) · [官网](https://magpiedb.com) · 组织维护

**AI agent 追踪数据存储：全文检索、整链路查询与 token/成本汇总**

基于 Rust 与 Tantivy 构建的 AI agent 追踪数据存储，支持对 prompt 与回复的全文检索、跨步骤整链路条件查询、按模型/用户/时间段的 token 与成本汇总；以 OpenTelemetry OTLP（HTTP/gRPC，GenAI 语义约定）接收数据，可作为 magpie-server 独立运行或以库形式嵌入 Rust/Node.js/Python 应用，数据存于单机文件夹。0.1.0 首个版本，README 声明单写者进程、无复制/故障转移等限制，生产使用前需阅读 limits。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对 prompt/reply 的词、短语、前缀与部分词全文检索
- 整链路查询：同一次运行不同步骤间的条件组合
- OpenTelemetry OTLP 接入（HTTP protobuf/JSON 与 gRPC），GenAI 语义约定映射为 span
- 三种嵌入方式：Rust/Node.js/Python 库，或独立 magpie-server，另有 --mask 数据脱敏选项

## 适用场景

- 检索 agent 运行日志中包含特定词或短语的 prompt 与回复
- 统计各模型、用户或时间段的 token 用量与成本
- 查询满足跨步骤条件的运行（如某步工具失败且后续某模型作答）
- 以库形式嵌入 Rust/Node.js/Python 应用本地存储追踪数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A trace store for AI agents.** Full-text search over prompts and replies, whole-trace queries and token/cost sums,
> L14: - **OpenTelemetry in**: OTLP over HTTP (protobuf or JSON) and gRPC, with the GenAI semantic conventions mapped to s
> L16: - **Embedded or server**: use the `magpiedb` library in Rust, Node.js or Python, or run `magpie-server`. A store is

## 星数曲线

```mermaid
xychart-beta
    title "magpiedb/magpie 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-09 4 → 2026-12-22 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3fe4d9af95dd` · [字段定义](../../DATASET.md)*
