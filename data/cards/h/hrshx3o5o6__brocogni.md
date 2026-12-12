# hrshx3o5o6/brocogni

⭐ 10 · TypeScript · MIT · 推送 2026-08-01 · [GitHub](https://github.com/hrshx3o5o6/brocogni) · [官网](https://www.npmjs.com/package/browser-cognition-mcp) · 个人维护

**为 AI agent 提供本地浏览器语义化观察的 MCP 服务器**

位于 AI agent 与 Playwright 之间的 MCP 服务器（stdio），把页面编译为带角色、名称、边界框、可见性、回退选择器链的语义节点图，供 agent 导航、观察、点击、抽取与 diff。支持 agentic 浏览循环与自愈 Playwright 脚本生成两种模式。完全本地运行，无 API key、无遥测；MIT 许可，npm 分发，为开发期工具不引入运行时依赖。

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

- 页面编译为语义节点图，agent 不接触原始 HTML
- 选择器带回退链（ARIA→text→XPath→关系兄弟节点）自愈
- 提供 11 个 MCP 工具：导航、观察、查找目标、操作、diff、截图等
- 生成带自动回退选择器的原生 Playwright 代码

## 适用场景

- 让支持 MCP 的 agent 在浏览器中导航并执行操作
- 生成在前端重构后仍可用的 Playwright 脚本
- 本地自动化中降低传递给 LLM 的上下文 token 量

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Brocogni is an open-source MCP server that sits between your AI agent and Playwright. Instead of dumping raw HTML i
> L17: - **Agentic browsing loop** -- The agent calls Brocogni tools directly: navigate, observe, click, extract, diff. Ea
> L62: The agent calls MCP tools in a loop: navigate to a URL, observe the page as structured semantic nodes, find targets
> L166: **Which agents does it work with?** Any MCP-compatible agent: Claude Code, Claude Desktop, Cursor, OpenCode, and o

## 星数曲线

```mermaid
xychart-beta
    title "hrshx3o5o6/brocogni 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `923943b45aff` · [字段定义](../../DATASET.md)*
