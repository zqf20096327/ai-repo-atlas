# RecursiveIntell/Gloss

⭐ 59 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/RecursiveIntell/Gloss) · 组织维护

**本地优先的源文档研究笔记本：导入资料后基于来源做问答与引用**

以 Tauri 2 + React 19 + Rust 实现的本地桌面笔记本，将导入的源文件、SQLite 状态、对话、笔记与运行回执存于各笔记本隔离目录。检索层提供本地 FTS5/BM25 与 HNSW 稠密检索及倒数排序融合，支持 all/selected/none 三种检索范围；聊天经 provider 适配器连接 Ollama、llama.cpp、OpenAI、Anthropic，产出带引用与回执的回答。Studio 模块生成报告、摘要、测验、思维导图等结构化输出，LLM 不可用时提供确定性回退。当前仅以源码分发，维护目标是 Linux x86_64，未提供 tagged 二进制发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 FTS5/BM25 与 HNSW 稠密检索，含倒数排序融合
- 可回放聊天事件与引用、回退、生成回执
- Studio 结构化输出（报告/测验/思维导图等）带确定性回退
- .glosspkg.tar.gz 笔记本打包归档，含 per-file SHA-256 校验

## 适用场景

- 把本地文档、URL、音视频导入笔记本后做来源可溯源的问答
- 在无云服务、数据不出本机的环境下做研究笔记
- 从导入资料生成学习指南、测验卡、大纲等结构化材料

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: > A local-first desktop notebook for source-grounded research and chat.
> L24: Gloss is for people who want a source-implemented local notebook that makes the intended path from imported source 
> L130: - Source-level provider adapters exist for Ollama, llama.cpp, OpenAI, and Anthropic. Automated transport contracts

## 星数曲线

```mermaid
xychart-beta
    title "RecursiveIntell/Gloss 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 46 --> 60
    line [47, 59, 59]
```

2026-12-03 47 → 2027-01-01 59（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `09232514cfba` · [字段定义](../../DATASET.md)*
