# lastreload/mnemonic-proxy

⭐ 85 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为编码 agent 管理上下文窗口的本地代理：逐字存档、按需召回**

位于编码 agent 与本地模型服务器之间的 Python 代理：当 prompt 增长时，将旧的工具输出与推理替换为单行回执，原文逐字存入本地 SQLite 归档；模型通过 recall 工具检索并读回所需内容，代理自行应答这些调用。支持保存引擎状态的服务器实现快速恢复会话。要求 Python ≥3.10、已运行的模型服务器（上下文 ≥16K）及可调用工具的模型；代理本身不运行模型，搜索按词而非按语义匹配。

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

- 旧工具输出逐字存入 SQLite 归档，不经摘要不丢弃
- recall 工具供模型检索读回归档内容，代理不感知
- 在支持的服务器上保存引擎状态，长会话秒级恢复
- 隐私为本地运行：仅与指定服务器通信，无遥测

## 适用场景

- 本地小上下文模型上让编码 agent 连续工作数小时
- 替代 agent 自带的 auto-compaction 避免摘要叠加摘要
- 长会话中断后从磁盘快速恢复上下文

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L20: It is for you if you run a local model server (Strata, llama-server, Ollama, LM Studio, Unsloth, ds4-server,
> L62: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09"]
    y-axis "stars" 60 --> 87
    line [62, 65, 67, 69, 71, 72, 75, 77, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-10 62 → 2026-12-09 85（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `94bb1c4d359f` · [字段定义](../../DATASET.md)*
