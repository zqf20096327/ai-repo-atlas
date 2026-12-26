# redd34/nightshift-grid

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/redd34/nightshift-grid) · 个人维护

**把闲置电脑组成容错本地 AI 批处理网格**

轻量分布式计算引擎：将闲置的笔记本、办公 PC 和迷你 PC 组成批处理与 GraphRAG 集群，各节点通过 Ollama 运行量化小模型（qwen3:4b、qwen2.5:3b、phi4-mini），中央协调器以租约方式分发分块任务。核心机制包括：用户触碰机器时节点毫秒级让出（基于 OS HID 空闲检测）、12 秒 TTL 带心跳的围栏租约、SQLite WAL 日志使协调器崩溃后可恢复、死信队列保护、结构化输出约束解码、可选 Qdrant 向量索引与 Baton relay 断点续跑。目标用户是需要在本地处理 PDF/日志等非结构化数据、不能上云的团队。已知基准数据来自单台 Mac，多机实测尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 围栏租约 + 心跳 + 死信机制保证分块不丢失
- 250ms 内 GPU 让出，覆盖模型加载与 prompt 评估阶段
- 按节点内存分层的调度（嵌入/实体抽取/重验证三档）
- 协调器崩溃后从 SQLite 恢复队列、结果与死信

## 适用场景

- 夜间利用办公室闲置 PC 批量抽取文档中的实体关系构建 GraphRAG
- 数据不能发云 API 的隐私敏感批量处理
- 把团队散落的笔记本聚合成零采购成本的本地推理网格

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L19: Nightshift Grid is a lightweight distributed compute engine ("SETI@home meets local enterprise
> L26: `qwen2.5:3b`, `phi4-mini`) via Ollama. A central coordinator hands out **leased** chunks.
> L50: Capability tiers decide what each node gets: Tier 1 (<8GB free) does embeddings and chunking,

## 星数曲线

```mermaid
xychart-beta
    title "redd34/nightshift-grid 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `285108b61c8d` · [字段定义](../../DATASET.md)*
