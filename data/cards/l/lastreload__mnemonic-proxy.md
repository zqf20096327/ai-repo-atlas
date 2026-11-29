# lastreload/mnemonic-proxy

⭐ 82 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**为本地模型编码 agent 管理上下文窗口的代理**

位于编码 agent 与本地模型服务器之间的上下文管理代理：当 prompt 增长时把旧工具输出替换为带 id 的一行回执，原文逐字存入本地 SQLite 归档，模型可通过代理自行应答的 recall 工具按词检索并读回；窗口仍满时写入 handoff 笔记开新段，支持引擎状态落盘实现秒级恢复。要求 Python ≥3.10、已运行的 OpenAI 兼容模型服务器（≥16K 窗口）和能调用工具的模型；代理自身不运行模型。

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

- 旧工具输出逐字归档到 SQLite，可用 recall 工具检索读回
- 在 32K 窗口内使长会话保持完整历史而非摘要的摘要
- 支持 llama-server/Strata 等引擎状态落盘，110K 会话 1.4s 恢复
- 按词检索而非语义检索，无共同词的改写可能查不到

## 适用场景

- 本地小上下文模型跑长时间编码会话，避免 auto-compaction 丢细节
- 找回几小时前写过的代码块或工具输出原文
- 长会话中断后快速恢复继续工作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L59: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-29"]
    y-axis "stars" 8 --> 88
    line [24, 26, 30, 37, 42, 44, 14, 57, 62, 65, 67, 69, 71, 72, 75, 77, 80, 81, 82, 82]
```

2026-10-27 24 → 2026-11-29 82（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f41f0260ba84` · [字段定义](../../DATASET.md)*
