# vfaraji89/tokalator

⭐ 19 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/vfaraji89/tokalator) · [官网](https://tokalator.ai) · 个人维护

**面向 AI 编码的上下文工程工具：token 预算与用量可视化**

以 VS Code 扩展、Claude Code 插件和 MCP server/CLI 三种形态提供：展示上下文预算、Claude Code/Copilot/Codex 的 token 用量与 API 等价成本、标签页相关性、当前模型定价（32 个计价模型）与代码地图，并提供 Secure Workspace 工作区安全功能。Claude Code 插件通过生命周期钩子刷新带来源链接的 GLOSSARY.md 与 SITE-MAP.md。AGPL-3.0 许可，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VS Code 扩展展示上下文预算与 API 等价成本，覆盖 32 个计价模型
- Claude Code 插件由生命周期钩子刷新 GLOSSARY.md 与 SITE-MAP.md
- MCP server 与 CLI 提供终端内 token 计数与预算
- Secure Workspace 工作区安全与代码地图功能

## 适用场景

- 在 VS Code 中查看 AI 编码会话消耗的 token 与成本
- 为 Claude Code 会话维护术语表与站点地图上下文
- 在终端里统计 token 用量并设置预算

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L5: Context budget, agent usage for Claude Code, Copilot and Codex, and code maps for your agents.
> L20: |`tokalator-extension-vs/`|The VS Code extension: context budget, Claude Code turns with API-equivalent cost, tab r
> L22: |`tokalator-mcp/`|The MCP server and CLI: token counts, budgets and Claude Code usage in Claude Code and your termi

## 星数曲线

```mermaid
xychart-beta
    title "vfaraji89/tokalator 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5ec428b67271` · [字段定义](../../DATASET.md)*
