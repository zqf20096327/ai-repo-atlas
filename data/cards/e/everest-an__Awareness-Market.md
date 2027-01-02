# everest-an/Awareness-Market

⭐ 13 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/everest-an/Awareness-Market) · [官网](https://awareness.market) · 个人维护 · 中文 README

**给 AI 编码智能体提供本地跨会话记忆的 MCP 服务器**

以本地守护进程 + MCP 服务器形式为 Cursor、Claude Code 等 13+ IDE 提供持久记忆：把决策、偏好、风险存为 Markdown 文件到 .awareness/ 目录，用 SQLite FTS5 与嵌入做关键词+语义混合检索，检索路径零 LLM 调用；提供渐进式召回（摘要→全文）与 Web 控制台。完全离线可用，无需账号；云同步为可选功能。要求 Node.js 18+，一条 npx 命令完成安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 文件存储 + SQLite FTS5 与嵌入混合检索
- 检索路径零 LLM 调用，LongMemEval R@5 96.0%
- 5 个 MCP 工具（初始化/召回/记录/查询/agent 提示）
- 13+ MCP 兼容 IDE 自动检测接入

## 适用场景

- 跨多个会话的长周期代码迁移保持上下文
- 团队交接时让 AI 记住既有实现决策与约束
- 多智能体共享决策历史与任务记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: Awareness is a memory plugin for AI coding agents — Cursor, Claude Code, Copilot, Cline, OpenCode, and any MCP clie
> L50: - Local-first MCP server with offline support
> L85: Any MCP-compatible IDE, including Cursor, Claude Code, Copilot, Cline, Windsurf, and others. ChatGPT Desktop: Setti

## 星数曲线

```mermaid
xychart-beta
    title "everest-an/Awareness-Market 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ca74962c7662` · [字段定义](../../DATASET.md)*
