# MrAryavart/atlas-memory

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MrAryavart/atlas-memory) · [官网](https://github.com/MrAryavart/atlas-memory#readme) · 个人维护

**给 AI agent 提供本地化记忆：原子化事实存储与混合检索**

以单个 SQLite 文件为存储的 agent 记忆层：每条事实存为带来源、置信度与 veracity 标签（stated/tool/inferred/imported）的原子句，事实变更走 supersede 链而非覆盖，重复项合并且保留来源。检索为 BM25+本地 bge-small 嵌入的混合模式，经 RRF 融合，查询时不联网。提供主动 recall（thoughts）、人机可编辑的 wiki 页面、recall 遥测与 CLI，可作为 Hermes 的 memory provider 插件。抽取阶段可调用 LLM（需配置端点），约 10 万原子内全量向量扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子化事实存储：source_ref+置信度+veracity 标签，supersede/merge 保留可审计历史
- 混合检索 FTS5+bge-small 本地嵌入，RRF 融合，explain=True 展示打分细节
- 查询时零网络零成本，全部在本地运行；JSONL 导出导入保持 id 与时间戳
- 提供 8+ 个 atlas_* 工具接口，可作为 Hermes memory provider

## 适用场景

- 为本地运行的 AI agent 持久化记忆并追溯每条事实来源
- 替代按查询计费的托管记忆服务，保持数据离线
- 让 agent 主动在相关时机召回记忆并从反馈中学习
- 将对话记录抽取为可审查、可修正的事实库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first memory for agents and the people they work for.**
> L13: is hybrid BM25 + local embeddings, fused with RRF. Nothing calls a network at query time.

## 星数曲线

```mermaid
xychart-beta
    title "MrAryavart/atlas-memory 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f7365119b0f4` · [字段定义](../../DATASET.md)*
