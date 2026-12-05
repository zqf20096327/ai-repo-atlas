# lastreload/mnemonic-proxy

⭐ 85 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**面向 AI 编码代理的上下文管理代理：原文归档与按需召回**

位于编码代理与本地模型服务器之间的代理：当提示增长时，把旧的工具输出替换为一行回执，原始文本逐字存入本地 SQLite 归档，模型通过 `recall` 工具检索读取；窗口仍满时写入交接笔记并开启新段，支持在可保存引擎状态的服务器上把状态落盘以快速恢复会话。需已运行的模型服务器（上下文 ≥16K）与可调用工具的模型；自身不运行模型。通过 pip 安装，各代理需指向代理地址并关闭其自带的自动压缩。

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

- 旧工具输出逐字存入本地 SQLite 归档，不摘要不丢弃，`recall` 工具按需读取
- 支持多代理接入：Claude Code、Codex、opencode、pi、Hermes、DeepSeek Harness、Continue 等
- 兼容多个本地模型服务器：Strata、llama-server、Ollama、LM Studio、Unsloth 等（OpenAI 兼容接口）
- 在支持的服务器上保存引擎状态，长会话数秒内恢复；全部数据留在本机，无遥测

## 适用场景

- 让本地小上下文模型支撑数小时的编码代理会话
- 避免长会话中摘要的摘要导致细节丢失与重复工作
- 多代理工作流中统一做上下文窗口管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L60: The proxy does not run a model itself. It talks to your server.
> L104: 3. **Recall.** The model gets a `recall` tool to search the archive and read any piece back. The proxy answers the

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 7 --> 92
    line [44, 14, 57, 62, 65, 67, 69, 71, 72, 75, 77, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-02 44 → 2026-12-05 85（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b52425da7e30` · [字段定义](../../DATASET.md)*
