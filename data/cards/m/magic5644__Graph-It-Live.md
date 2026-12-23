# magic5644/Graph-It-Live

⭐ 64 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/magic5644/Graph-It-Live) · [官网](https://magic5644.github.io/Graph-It-Live/) · 个人维护

**开发者代码依赖图分析工具：VS Code 插件、CLI 与 MCP 服务**

Graph-It-Live 分析代码库的导入、符号、调用、循环依赖、未用导出与变更影响，提供文件依赖图、Symbol View、跨文件 Live Call Graph、架构视图与规则检查。可作为 VS Code 扩展、独立 CLI（npm 全局安装）或 MCP 服务运行，供 GitHub Copilot、Claude Code、Cursor 等 AI 客户端调用，共 26 个 MCP 工具。分析本地执行，支持 TS/JS、React、Vue、Svelte、Python、Rust、C#、Go、Java、GraphQL。提供 CI review-pr 审查 Git diff 与 GitHub Action 门禁。开发需 Node.js 22+。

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

- 文件/符号/调用三层代码图视图与依赖结构矩阵
- graphit.architecture.json 声明架构规则并可门禁 CI
- MCP 服务与原生 Copilot 工具，输出 TOON 紧凑格式
- review-pr 审查 diff 并可阻断风险 PR

## 适用场景

- 在 VS Code 中查看项目依赖图与跨文件调用关系
- 用架构规则约束团队代码分层并在 CI 中检查
- 让 AI 助手通过 MCP 查询代码库结构与变更影响
- PR 合并前自动检查破坏性签名与循环依赖

## 场景标签

 · 领域:开发者工具/静态分析

## 证据(README 行号)

> L14: Graph-It-Live analyzes imports, symbols, calls, cycles, unused exports, and change impact. Use it as a VS Code exte
> L83: ## AI integrations
> L101: Full setup, the 26 MCP tools, the native Copilot tools, and ready-to-copy configurations: AI integrations.

## 星数曲线

```mermaid
xychart-beta
    title "magic5644/Graph-It-Live 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-23"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-24 63 → 2026-12-23 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c244d0f0e094` · [字段定义](../../DATASET.md)*
