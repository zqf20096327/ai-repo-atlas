# IvenKooLab/loci

⭐ 91 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/IvenKooLab/loci) · 组织维护 · 中文 README

**给 AI 编码工具提供可溯源共享记忆的本地 MCP 服务器**

loci 为多个 AI 工具提供同一份本地知识库：混合检索（向量+BM25）返回带 `file > section` 引用的答案，记忆以 Markdown 文件持久化，支持 supersession 链的决策历史、基于引用/反馈台账的 memory-health 报告、按精确键存取的结构化状态，以及内置 Web 控制台和 harness 记忆发现。索引与文件留在本机，embedding/chat 请求发往所配置的 provider，可用本地端点离线运行。提供 Python 版（PyPI/源码）与 Rust 原生单二进制版（SQLite 存储，功能为子集）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索返回 file > section 引用，支持逐条声明核验（--verify）
- MCP 工具集覆盖检索、记忆存取、结构化状态、治理与质量扫描
- supersession frontmatter + loci history 维护决策替换链
- Rust 原生构建：单二进制、索引为单个 SQLite 文件，支持导入/导出迁移

## 适用场景

- 让多个 MCP 客户端共享同一份笔记索引与持久记忆
- 向 AI 工具提问并核对答案引用的原文段落
- 按引用与纠错证据清理过时或无效的记忆笔记
- 在无 API key/无网络环境下先用 BM25 关键词检索试用

## 场景标签

`知识库管理` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: loci — shared memory for your AI tools
> L22: loci combines vector search with BM25 and returns answers with `file > section` citations. Your files and index sta
> L177: Point each MCP client at the **same `LOCI_HOME`** so they share the same config, index and memory files:

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/loci 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-27", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 103
    line [101, 102, 101, 91, 91]
```

2026-11-18 101 → 2026-12-17 91（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2b29168c4a30` · [字段定义](../../DATASET.md)*
