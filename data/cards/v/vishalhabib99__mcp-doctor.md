# vishalhabib99/mcp-doctor

⭐ 34 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vishalhabib99/mcp-doctor) · [官网](https://vishalhabib99.github.io/mcp-doctor/) · 个人维护

**MCP 服务器与调用它的 AI agent 的静态检查与测试工具**

针对 MCP 服务器全生命周期的检查工具：静态扫描源码找出会让 agent 调用出错的问题（如 null 默认值、stdio 混入 stdout），支持 --fix 自动修复、发布间 schema 变更对比、对运行中服务器的模糊测试，以及 guard 钩子拦截线上调用中谎报成功或泄露密钥的情况。输出 SHIP/FIX-FIRST/BLOCK 三档裁决。支持 Python/TypeScript/Go/Rust，可作为 CLI、GitHub Action、pre-commit、浏览器版或 Claude Code/Codex/Cursor 插件运行。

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

- 静态扫描不运行代码，给出质量与安全两个独立评分
- --fix 自动修复限定安全可改项，补丁写盘前重新解析
- fuzz 与 verdict 命令对运行中服务器做坏输入测试并输出 SHIP/FIX-FIRST/BLOCK
- 可浏览器运行（Pyodide）或作为 GitHub Action 在每个 PR 上检查

## 适用场景

- 发布 MCP 服务器前检查工具描述与参数能否被 agent 正确调用
- 在 CI 中拦截引入 schema 破坏性变更的 PR
- 检测 agent 调用中谎报成功或提示注入导致密钥外泄的情况

## 场景标签

 · 领域:AI 生态/开发者工具

## 证据(README 行号)

> L3: **Evals and guardrails for AI agents and the MCP tools they call.** Lint, fuzz and guard a server to catch what brea
> L5: An agent is only as reliable as the tools it calls, and most MCP servers ship unchecked: tools with no description, 

## 星数曲线

```mermaid
xychart-beta
    title "vishalhabib99/mcp-doctor 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 35
    line [16, 31, 34]
```

2026-12-21 16 → 2026-12-24 34（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d80519eca2e4` · [字段定义](../../DATASET.md)*
