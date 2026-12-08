# zilliztech/memsearch

⭐ 3,016 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/zilliztech/memsearch) · [官网](https://zilliztech.github.io/memsearch/) · 组织维护

**为多个 AI 编码 agent 提供持久统一记忆层**

MemSearch 是面向 AI 编码 agent 的持久化语义记忆层：自动捕获各 agent 会话并摘要为 Markdown 文件，用嵌入模型与 Milvus 建立索引，支持跨 Claude Code、Codex、Antigravity、DeepSeek Harness、OpenClaw、OpenCode、Pi、WorkBuddy 共享记忆。检索采用 3 层渐进式召回与稠密向量+BM25 混合搜索，SHA-256 哈希去重，文件监视器实时同步。以 Markdown 为源数据、Milvus 为可重建的影子索引；面向 agent 用户提供插件即装即用，面向开发者提供 CLI 与 Python API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个记忆跨 8 个 agent 平台共享，一个会话可被其他 agent 检索
- Markdown 为源数据，Milvus 作为可重建的影子索引
- 稠密向量 + BM25 稀疏 + RRF 重排的混合检索，SHA-256 去重与实时同步
- 从重复工作流蒸馏可安装的 agent skills（程序性记忆层）

## 适用场景

- 让 Claude Code 会话中的决策在 Codex 会话中可被召回
- 跨项目维护 PROJECT.md / USER.md 持久笔记
- 把常用工作流沉淀为可复用的 agent 技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Cross-platform semantic memory for AI coding agents.
> L37: - 🌐 **All Platforms, One Memory** — memories flow across Claude Code, Codex, Antigravity, DeepSeek Harness, OpenCla
> L38: - 👥 **For Agent Users**, install a plugin and get persistent memory with zero effort; **for Agent Developers**, use

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/memsearch 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2819 --> 3024
    line [2836, 2856, 2862, 2865, 2872, 2878, 2882, 2891, 2893, 2899, 2909, 2912, 2917, 2922, 2930, 2939, 2946, 2953, 2961, 2968, 2971, 2978, 2988, 2998, 3004, 3007, 3007]
```

2026-11-08 2,836 → 2026-12-08 3,007（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fcdef9488c11` · [字段定义](../../DATASET.md)*
