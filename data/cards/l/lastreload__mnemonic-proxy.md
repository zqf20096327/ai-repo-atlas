# lastreload/mnemonic-proxy

⭐ 102 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为本地模型编码 agent 提供上下文管理的代理**

位于编码 agent 与本地模型服务器之间的代理：旧工具输出被替换为带 id 的占位条目，原文逐字存入本地 SQLite 归档，模型通过代理提供的 recall 工具按需检索读取；支持在支持的引擎上保存引擎状态以实现快速恢复会话。要求 Python 3.10+、已运行的模型服务器（上下文窗口 ≥16K）和支持工具调用的模型；代理自身不需要数据库、向量库、嵌入模型、GPU 或 API key。默认监听 127.0.0.1，不提供 HTTPS。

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

- 逐字归档到本地 SQLite，模型用 recall 工具按需读回原文
- 无需数据库/向量库/嵌入模型，仅 Python 3.10+ 标准库
- 在 llama-server、Strata 等支持引擎上保存引擎状态实现快速恢复
- mnemonic-mcp 以只读 MCP 服务同一归档供新会话检索

## 适用场景

- 让本地小上下文模型跑数小时的编码 agent 会话而不过度压缩
- 新会话只读检索此前长会话中的历史工具输出
- 本地隐私环境下管理 agent 上下文，数据不出本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L92: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 83 --> 103
    line [84, 85, 86, 87, 88, 94, 98, 100, 101, 102, 102]
```

2026-12-02 84 → 2026-12-31 102（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0364c311ae5c` · [字段定义](../../DATASET.md)*
