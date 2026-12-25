# vishalhabib99/mcp-doctor

⭐ 35 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vishalhabib99/mcp-doctor) · [官网](https://vishalhabib99.github.io/mcp-doctor/) · 个人维护

**MCP 服务器与 AI agent 的 lint、测试与守护工具**

面向 MCP 服务器及其调用的 AI agent 的检查工具：提供 lint、静态扫描、--fix 自动修复、fuzz 测试、evals 与 guard 守护，输出 SHIP/FIX-FIRST/BLOCK 裁决。可读取 Claude Code、Claude Desktop、Cursor、VS Code、Windsurf、Gemini CLI、Codex 的配置并启动检查其中的服务器，估算工具定义的 token 成本；另以 GitHub Action、pre-commit、浏览器版与插件形式运行。支持 Python、TypeScript、Go 与 Rust 编写的服务器。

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

- checkup 检查已安装于各应用的 MCP 服务器并给出修复建议
- fuzz 与 verdict 输出 SHIP/FIX-FIRST/BLOCK 发布裁决
- guard 在运行时拦截虚假成功与提示注入外泄密钥
- 以 GitHub Action、浏览器（Pyodide）与编辑器插件多种形式提供

## 适用场景

- 发布 MCP 服务器前做 fuzz 与质量/安全评分检查
- 排查 Claude Code、Cursor 等应用里启动失败的 MCP 服务器
- 在 CI 中对每个 PR 运行扫描并提出一键修复
- 压缩大型服务器的工具定义以节省上下文 token

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L22: **Evals and guardrails for AI agents and the MCP tools they call.** Lint, fuzz and guard a server to catch what bre
> L24: An agent is only as reliable as the tools it calls, and most MCP servers ship unchecked: tools with no description,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8582d66c85a2` · [字段定义](../../DATASET.md)*
