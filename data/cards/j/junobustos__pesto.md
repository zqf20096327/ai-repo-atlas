# junobustos/pesto

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/junobustos/pesto) · [官网](https://litica.org/pesto) · 组织维护

**AI agent 的本地自托管记忆服务器，经 MCP 接入**

Pesto 在用户机器上运行本地记忆服务器，提供笔记存储与检索的 HTTP API（默认 127.0.0.1:18080，API key 鉴权），agent 可通过 MCP 协议接入同一份记忆。上下文可放入共享的 Spaces，私有记忆保持本地。提供桌面应用安装路径与 macOS/Linux/Windows 主机安装脚本，安装器在缺少容器运行时会自动安装并启动。由 Litica 维护，MIT 许可，配套文档含架构与记忆基准说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行的记忆服务器，REST API + API key 鉴权
- 通过 MCP 让 Claude Code、Codex、Cursor 共享同一记忆
- Spaces 共享上下文，私有记忆仅存本地
- 桌面应用一键安装，缺容器运行时自动补装

## 适用场景

- 给本地 AI agent 加可持久化的记忆层
- 让多个 agent 工具共享同一份上下文记忆
- 在不上传数据的前提下自托管 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Pesto runs a local memory server on your machine. Store notes, search them, and connect agents over MCP. Shared con
> L46: More detail is in the quickstart. After `pesto login http://127.0.0.1:18080`, run `pesto connect` to plug Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "junobustos/pesto 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `01f9be242d28` · [字段定义](../../DATASET.md)*
