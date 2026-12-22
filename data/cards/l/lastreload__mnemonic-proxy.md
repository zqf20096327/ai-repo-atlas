# lastreload/mnemonic-proxy

⭐ 98 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为本地模型上的编码 agent 管理上下文的代理：归档并按需召回**

一个位于编码 agent 与本地模型服务器之间的代理：当上下文窗口将满时，旧的工具输出被替换为带 id 的单行回执，原文逐字存入本地 SQLite 归档，模型通过 `recall` 工具搜索并读回。支持的 agent 包括 Claude Code、Codex、opencode 等，模型服务器包括 llama-server、Ollama、LM Studio 等 OpenAI 兼容服务器。仅依赖 Python 3.10+ 标准库，无数据库服务器、向量库、嵌入模型。快速恢复（保存引擎状态）仅限 llama-server 与 Strata 等支持的服务器；搜索按词匹配而非语义。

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

- 逐字归档：旧工具输出不摘要、不丢弃，存入本地 SQLite 文件
- 代理自行响应 recall 工具调用，模型可搜索并读回原文
- 支持的服务器上可将引擎状态存盘，长会话秒级恢复
- 无数据库、向量库、嵌入模型、Docker、GPU、API key 依赖

## 适用场景

- 本地小上下文窗口模型上让编码 agent 长时间工作
- 避免 auto-compaction 摘要导致遗忘细节与重复研究
- 长会话中断后快速恢复到之前状态

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L22: any OpenAI-compatible server) and a coding agent (Claude Code, Codex, opencode, pi, omp, Hermes, DeepSeek Harness, 
> L75: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 81 --> 99
    line [82, 83, 84, 85, 86, 87, 88, 94, 98]
```

2026-11-23 82 → 2026-12-22 98（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7dd547debaee` · [字段定义](../../DATASET.md)*
