# IvenKooLab/loci

⭐ 90 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/IvenKooLab/loci) · 组织维护 · 中文 README

**为 AI 编码工具提供可核查共享记忆：混合检索、引用问答与 MCP 接入**

面向多 AI 编码工具的本地记忆层：将向量检索与 BM25 融合返回带 file > section 引用的答案，记忆以 Markdown 文件存储并保留在本机。通过 MCP 服务器与 HTTP 后端让多个 MCP 客户端共享同一实例，提供 harness 记忆发现、决策更替链追踪（loci history）、引用/纠错台账驱动的记忆健康报告（loci memory-health），以及内置 Web 控制台。Python 3.11+ 运行，另有 Rust 原生构建（SQLite 单文件索引），部分 MCP 工具仍仅 Python 实现。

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

- 混合检索（向量 + BM25），答案附 file > section 引用并可逐条核验
- MCP 多客户端共享同一实例，记忆为本地 Markdown 文件
- supersedes/effective frontmatter 与 loci history 追踪决策更替链
- 引用台账 + 反馈驱动的 memory-health 报告与内置 Web 控制台

## 适用场景

- 让多个 AI 编码工具共享同一份本地项目决策记忆
- 向 AI 提问时核对答案引用的原始笔记段落
- 定期检查哪些记忆笔记被引用、被纠错或已成死重
- 在 Obsidian 等现有编辑器工作流中保持笔记可读可索引

## 场景标签

`RAG` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: loci — shared memory for your AI tools
> L177: Point each MCP client at the **same `LOCI_HOME`** so they share the same config, index and memory files:
> L42: |Carry context between AI tools|MCP tools share one instance; durable memories are Markdown files|

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/loci 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 87 --> 102
    line [101, 91, 88, 90, 90]
```

2026-12-02 101 → 2027-01-01 90（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `dbff41165f61` · [字段定义](../../DATASET.md)*
