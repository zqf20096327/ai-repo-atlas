# lastreload/mnemonic-proxy

⭐ 87 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**给本地模型编码 agent 的上下文管理代理：保留全文可按需召回**

一个位于编码 agent 与本地模型服务器之间的代理层：当上下文窗口将满时，把旧的工具输出替换为带 id 的单行回执，原文逐字存入本地 SQLite 归档，模型通过 recall 工具按需检索回读；支持在能保存引擎状态的服务器上持久化状态以快速恢复会话。面向运行本地模型服务（llama-server、Ollama、LM Studio 等兼容 OpenAI 接口）并用 Claude Code、Codex 等编码 agent 的用户，替代自动压缩（auto-compaction）路径。限制：搜索按词匹配而非语义，快速恢复仅限支持保存状态的服务器。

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

- 旧工具输出逐字存入 SQLite 归档，模型用 recall 工具按需读回
- 单 GPU 12GB 上 3 小时会话 448K tokens 历史、峰值 105K 在窗口内（自述数据）
- 支持保存引擎状态的服务器上 110K 会话约 1.4 秒恢复
- 兼容 OpenAI 接口的服务器，配置 Claude Code/Codex/opencode 等多 agent

## 适用场景

- 本地小上下文模型跑数小时编码会话而不丢失早期细节
- 替掉 agent 的 auto-compaction，避免'摘要的摘要'
- 恢复长会话时快速从磁盘载入引擎状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L62: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 76 --> 88
    line [77, 80, 81, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-18 77 → 2026-12-17 87（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `039edce608f8` · [字段定义](../../DATASET.md)*
