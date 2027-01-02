# huggingface/funes

⭐ 1,905 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/huggingface/funes) · 组织维护

**AI 编码代理的持久化会话记忆库：索引并召回历史会话**

跨多个 AI 编码代理索引过去的会话记录，写入本地 Lance 数据集并用固定本地嵌入模型向量化；召回时融合向量与 BM25 检索、经交叉编码器重排。记忆可发布为 Hugging Face 数据集供他人或其他机器召回，发布时有凭据脱敏门控。支持 Claude Code、Codex 等代理集成，提供 recall/get/ask/push 等 CLI 命令与 MCP 模式；自身不含生成模型，回答需借用代理完成。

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

- 多代理共享单一记忆库，每次命中标注来源代理
- 向量+BM25 融合检索并经交叉编码器重排
- 记忆发布为 Hugging Face 数据集，私有默认，带凭据脱敏门控
- 会话边界自动索引，代理可自发调用 recall

## 适用场景

- 让编码代理在任务中回忆此前的决策与理由
- 在不同代理（Claude Code/Codex）之间延续工作上下文
- 将团队工作过程作为数据集发布共享并供他人检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Durable memory for your AI coding agents.** `funes` indexes your past sessions across all of them
> L88: Models work the same way. funes runs pinned local embedding and reranking models, but no generative
> L152: is parsed into a generic turn/block shape, chunked, written to a local Lance dataset, and embedded

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/funes 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 483 --> 2012
    line [610, 652, 766, 790, 803, 807, 813, 823, 827, 829, 832, 834, 836, 838, 839, 841, 862, 866, 868, 994, 1371, 1649, 1872, 1885, 1885]
```

2026-12-03 610 → 2027-01-02 1,885（+1,275）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8d20a9abe632` · [字段定义](../../DATASET.md)*
