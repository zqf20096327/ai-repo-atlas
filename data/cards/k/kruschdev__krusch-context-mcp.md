# kruschdev/krusch-context-mcp

⭐ 83 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kruschdev/krusch-context-mcp) · [官网](https://krusch.dev) · 个人维护

**为 AI 编程代理提供跨会话持久记忆的 MCP 服务器**

以 MCP 服务器形式为 Cursor、Claude Code 等编程代理提供持久工作记忆：通过 5 个动词（retrieve/remember/revise/nudge/health）存储架构决策、不变量与经验教训，支持近重复检测、事实被取代时的谱系追踪、基于 SHA-256 行区间的漂移检测，以及在提交前用 nudge 审计 diff 是否违反项目约束。默认用内置 node:sqlite 运行，100% 本地、无云依赖；可选 PostgreSQL 16 + pgvector 用于多机多代理场景。嵌入默认离线确定性关键词模式，可选 Ollama 或 OpenRouter。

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

- 5 个规范动词的 MCP 工具集，schema 约 950 token
- SHA-256 行区间溯源与代码漂移自愈/标记
- 写入采用封闭分类法（5 类）与 ≥0.85 余弦近重复检测
- 默认 SQLite 全本地运行，零 Docker、零 API key 可验证

## 适用场景

- 让编程代理跨会话记住项目的架构决策与规则
- 提交前自动检查 diff 是否违反项目不变量
- 多机多代理共享集中式记忆库（PostgreSQL 模式）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Krusch Context MCP** gives AI coding agents (Cursor, Claude Code, Windsurf, Antigravity) persistent working memor
> L37: * **Not a cloud SaaS platform**: Runs 100% locally on your machine with zero external cloud dependencies.
> L76: Krusch Context MCP exposes strictly **5 canonical verbs** designed to fit into standard coding workflows:

## 星数曲线

```mermaid
xychart-beta
    title "kruschdev/krusch-context-mcp 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-12-01 83 → 2026-12-30 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7a5a410a181a` · [字段定义](../../DATASET.md)*
