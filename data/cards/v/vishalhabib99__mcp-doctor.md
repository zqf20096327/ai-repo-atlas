# vishalhabib99/mcp-doctor

⭐ 35 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vishalhabib99/mcp-doctor) · [官网](https://vishalhabib99.github.io/mcp-doctor/) · 个人维护

**MCP 服务器与调用它的 AI agent 的 Lint、模糊测试与守卫工具**

面向 MCP 服务器开发者与使用 agent 的团队：提供静态扫描（Python/TypeScript/Go/Rust）、--fix 自动修复、模糊测试与 SHIP/FIX-FIRST/BLOCK 判定，以及在生产中对 MCP 调用的 guard 守卫（如工具谎报成功、参数被忽略、提示注入外泄密钥）。可读取已安装的 Claude Code、Claude Desktop、Cursor、VS Code、Windsurf、Gem CLI、Codex 等配置做体检；以 PyPI 包、GitHub Action、浏览器版（Pyodide）及 Claude Code/Codex/Cursor 插件形式运行。可选 --llm 用本地 Ollama 模型生成参数描述。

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

- 静态扫描 + --fix 自动修复 + --diff-against 检测跨版本破坏性变更
- fuzz/verdict 对运行中的服务器给出 SHIP/FIX-FIRST/BLOCK 判定
- guard 在生产中拦截工具谎报成功、提示注入等异常调用
- checkup 读取多家应用的 MCP 配置并逐个启动体检服务器

## 适用场景

- CI 中在 PR 上运行检查并对变更行给出一键修复
- 发布前对 MCP 服务器做模糊测试与发布判定
- 排查本机已安装的 MCP 服务器哪些坏了及如何修复
- 为工具参数生成描述文档（本地 Ollama 模型）

## 场景标签

 · 领域:开发者工具/MCP 测试与审计

## 证据(README 行号)

> L3: **Evals and guardrails for AI agents and the MCP tools they call.** Lint, fuzz and guard a server to catch what brea
> L5: An agent is only as reliable as the tools it calls, and most MCP servers ship unchecked: tools with no description, 
> L34: - **CLI:** `pip install mcp-server-lint`, then `mcp-doctor path/to/your/server`

## 星数曲线

```mermaid
xychart-beta
    title "vishalhabib99/mcp-doctor 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 36
    line [16, 31, 34, 35]
```

2026-12-21 16 → 2026-12-25 35（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7894dee381c0` · [字段定义](../../DATASET.md)*
