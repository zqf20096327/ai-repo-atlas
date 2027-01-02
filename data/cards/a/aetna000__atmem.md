# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 组织维护

**为多个 AI 编码代理提供带治理的共享本地记忆**

AtMem 将 Claude Code、Codex、Gemini CLI、Copilot 等编码代理的会话历史与记忆汇总到一个本机加密的 SQLite 存储（SQLCipher）中，内置本地嵌入模型 nomic-embed-text v1.5（ONNX Runtime）做语义检索，无需 API key。每个代理持有独立密钥与访问规则，每次读取生成签名的 Context Receipt；`atmem incident` 命令可沿回执追溯被污染记忆的所有接触者并冻结其回写。提供 MCP 服务器、CLI 与兼容 Mem0 API 的 Python 接口，团队可选用 Postgres/pgvector/Qdrant 后端或 atmem.ai 账户同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理共享记忆：读取各代理会话文件（只读），按项目控制工作区可见范围
- Context Receipt 签名回执记录每次读取，支持一条命令追溯并冻结被污染记忆
- 本地运行嵌入模型，语义检索无 API key；可复用已有本地 Ollama 模型
- MCP 服务器、CLI、Python API（与 Mem0 调用接口一致）三种接入方式

## 适用场景

- 让 Claude Code 与 Codex 等多个代理共享同一份项目记忆，免去重复说明
- 发现某条被污染的记忆后，追溯并阻止其进入所有代理的检索
- 跨代理检索历史会话内容（关键词、语义或只读 SQL）
- 在本地仪表盘查看代理记住了什么、谁与谁共享、使用频率

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Shared AI memory with governance
> L222: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2027-01-02"]
    y-axis "stars" 15 --> 28
    line [16, 17, 27, 27]
```

2026-12-04 16 → 2027-01-02 27（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `142cdafe15dd` · [字段定义](../../DATASET.md)*
