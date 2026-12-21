# QuoteMem/QuoteMem

⭐ 28 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护

**AI agent 的本地长期记忆 MCP 服务器：每条记忆可溯源**

以本地 MCP 服务器形式运行的长期记忆服务：连接的工具共享一份本地记忆，每条记忆保存其来源原文的字节区间引用；更新时旧记忆保留为 past 并与新记忆链接，遗忘按用户指名的范围执行并保留墓碑记录、后续消息对其复查。处理流程为：保存消息原文→模型提出带引用的事实→程序校验引用与日期→按向量相似度和 BM25 选取对比记忆→judge 模型复核（替换类变更需两次一致）→写入。提供 npm 安装与 Windows/Mac 桌面应用，嵌入模型可选本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆链接到源消息的字节区间引用
- 更新保留旧版本（past 标记），遗忘写入墓碑并复查后续消息
- 对比检索同时使用向量相似度与 BM25
- 支持 CLI 与 Windows/Mac 桌面应用，嵌入可选本地模型

## 适用场景

- 为 Claude Code、Cursor 等 MCP 客户端提供共享的本地长期记忆
- 需要每条 AI 记忆都能回溯到原始话语的审计场景
- 对 AI 助手执行精细的遗忘并核验结果完整性

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: QuoteMem is a long-term memory service for AI agents that keeps the exact
> L92: QuoteMem runs one local service. By default, connected tools share one
> L96: from runs of `quotemem serve` with its defaults: the `agent` Add mode and

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15 --> 33
    line [16, 24, 31, 32, 29, 28, 28]
```

2026-12-03 16 → 2026-12-21 28（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6c4b05c8790a` · [字段定义](../../DATASET.md)*
