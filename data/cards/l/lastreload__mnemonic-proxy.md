# lastreload/mnemonic-proxy

⭐ 94 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lastreload/mnemonic-proxy) · [官网](https://lastreload.github.io/mnemonic-proxy/) · 个人维护

**面向 AI 编码 agent 的上下文管理代理，逐字归档并按需召回**

Mnemonic Proxy 位于编码 agent 与本地模型服务器之间：当提示增长时，将旧的工具输出与推理内容替换为一行回执，原文逐字存入本地 SQLite 归档，并给模型提供 recall 工具按需检索读回；窗口仍满时模型写交接笔记并开启新段。支持在可保存引擎状态的服务器上把状态落盘以实现快速恢复会话。通过 pip 安装，本地运行，无遥测，数据保留在本机。要求 Python ≥3.10、已运行的模型服务器（上下文 ≥16K）与支持工具调用的模型。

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

- 旧输出逐字归档到 SQLite，模型经 recall 工具按需读回
- 可保存引擎状态的服务器上会话从磁盘秒级恢复
- 自带 check 子命令逐行提示上游配置是否就绪
- 提供 uvx demo 以脚本化假模型演示归档与召回

## 适用场景

- 让本地小上下文模型支撑数小时的编码 agent 长会话
- 避免 auto-compaction 导致的摘要退化与重复劳动
- 需恢复数小时前会话细节（如早期代码块原文）
- 本机隐私环境下归档 agent 全部上下文

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Mnemonic Proxy lets a coding agent work for hours with a local model, even when the model's context window is small
> L16: Mnemonic Proxy works differently. It sits between your agent and your model server. Old tool outputs leave the
> L62: The proxy does not run a model itself. It talks to your server.

## 星数曲线

```mermaid
xychart-beta
    title "lastreload/mnemonic-proxy 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 80 --> 95
    line [81, 82, 83, 84, 85, 86, 87, 88, 94]
```

2026-11-22 81 → 2026-12-21 94（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7125b57d6eba` · [字段定义](../../DATASET.md)*
