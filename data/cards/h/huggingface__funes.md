# huggingface/funes

⭐ 803 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/huggingface/funes) · 组织维护

**为 AI 编码 agent 索引并检索历史会话的可持久化记忆工具**

funes 将多个编码 agent 的历史会话解析为统一的 turns 格式，分块后写入本地 Lance 数据集，用本地嵌入模型做向量检索并与 BM25 融合、以 cross-encoder 重排，供 agent 在任务中通过 recall 工具调取过往决策与依据。记忆可作为数据集发布到 Hugging Face Hub，支持跨 agent、跨机器共享；推送前有凭证脱敏门控。安装脚本覆盖 Linux/macOS/Windows，通过 `funes add` 接入支持的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次索引、多 agent 共享：每个命中标注来源 agent
- 本地嵌入+BM25 融合检索，cross-encoder 重排
- 记忆以数据集形式发布/读取 Hugging Face Hub，默认私有
- 发布门控自动脱敏凭证，无法脱敏的内容被扣留

## 适用场景

- 让编码 agent 在任务中自动调取此前会话的决策与理由
- 团队把决策过程作为数据集共享，供他人 recall
- 在 Claude Code 与 Codex 等不同 agent 间切换而不丢失历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Durable memory for your AI coding agents.** `funes` indexes your past sessions across all of them
> L149: `funes add` runs one loop: **index** what you've done, **recall** it when it matters — and index what
> L152: with a pinned local model; recall fuses vector + BM25 search, and reranks the pool with a cross-encoder.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/funes 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 568 --> 824
    line [589, 592, 591, 592, 593, 594, 595, 597, 598, 600, 601, 602, 603, 602, 606, 604, 608, 610, 652, 766, 790, 803, 803]
```

2026-11-08 589 → 2026-12-08 803（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3d9c33c0fbce` · [字段定义](../../DATASET.md)*
