# sovantica/engrava

⭐ 12 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sovantica/engrava) · [官网](https://engrava.ai) · 组织维护

**给 AI agent 提供本地文件记忆库的工具**

以进程内单个 SQLite 文件为载体的 agent 记忆库：agent 通过 remember 写入偏好/决策/事实，recall 按关键词、时间与优先级排序检索，配置嵌入提供方后可按语义搜索；记忆可互相链接，事实携带失效日期。提供 Python 库（pip 安装）、CLI 与 engrava-mcp 服务器，供 Claude Code、Cursor、Windsurf、VS Code 等 MCP 客户端接入。无嵌入配置时写入不调用模型，检索仅匹配词面。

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

- 记忆存于单个 SQLite 文件，可在进程内运行，无子进程、无开放端口
- 混合检索：关键词+时间+优先级，可选嵌入实现语义搜索
- 提供 engrava-mcp，一行命令接入 Claude Code 等 MCP 客户端
- 附 LongMemEval-S 基准结果与可复现配置

## 适用场景

- 让 coding agent 跨会话记住项目偏好与决策，不必每次重新说明
- 在 Python agent 进程内嵌入持久记忆，不运行数据库服务
- 用 CLI 快照/查看 agent 存入的记忆文件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Memory your agent can query, in one SQLite file inside your process.**
> L9: - Python developers building agents who want memory without running a database service.
> L44: `engrava-mcp` gives any MCP client that starts a local (stdio) server a memory. In Claude Code, one line:

## 星数曲线

```mermaid
xychart-beta
    title "sovantica/engrava 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-04 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ea624349f9a5` · [字段定义](../../DATASET.md)*
