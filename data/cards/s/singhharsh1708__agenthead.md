# singhharsh1708/agenthead

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/singhharsh1708/agenthead) · [官网](https://singhharsh1708.github.io/agenthead/) · 个人维护

**给编码 agent 的本地上下文层：按任务打包上下文并记录验证**

以 CLI 和 MCP 服务器形式运行的本地工具：按 token 预算为任务打包上下文文件，被省略的内容可通过句柄按字节恢复，用 tree-sitter 图导航 TypeScript/JavaScript/Python 代码的定义与引用，并记录验证台账——任务只有在变更通过检查后才算完成。工具本身不调用模型、无需 API key，模型由用户已装的 agent（Claude Code、Codex、Cursor 或任意 MCP 客户端）自行调用。需要 Node 22/24/26，支持 Claude Code 插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按 token 预算打包任务上下文，省略内容可字节级恢复
- tree-sitter 代码图覆盖 TypeScript、JavaScript、Python
- 验证台账：变更后通过检查才算任务完成
- 本地运行、不调用模型、无需 API key、过滤密钥

## 适用场景

- 让 Claude Code/Codex/Cursor 在大仓库中只读任务相关文件
- 要求每次代码变更附带通过检查的证据
- 多个 agent 共享项目决策与任务记忆

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local context layer for coding agents. AgentHead decides what your agent sees for
> L9: actually verified. It ships as a CLI and an MCP server.
> L11: AgentHead runs on your machine and never calls a model, so **no API key is needed**.

## 星数曲线

```mermaid
xychart-beta
    title "singhharsh1708/agenthead 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9080afd1e3df` · [字段定义](../../DATASET.md)*
