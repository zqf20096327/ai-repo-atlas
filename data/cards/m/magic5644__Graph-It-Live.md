# magic5644/Graph-It-Live

⭐ 64 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/magic5644/Graph-It-Live) · [官网](https://magic5644.github.io/Graph-It-Live/) · 个人维护

**把代码库可视化为依赖图的 VS Code 扩展、CLI 与 MCP 工具**

Graph-It-Live 分析代码库的导入、符号、调用、循环依赖、未用导出与变更影响，以文件依赖图、Symbol View、Live Call Graph 和架构视图呈现，支持 Louvain 聚类与依赖结构矩阵。可通过 graphit.architecture.json 声明架构规则并用 check-architecture 在 CI 中把关，review-pr 审查 Git diff 并有 GitHub Action 门禁。分发形态包括 VS Code 扩展、全局 npm CLI，以及向 GitHub Copilot、Claude Code 等 AI 客户端提供 25 个 MCP 工具与五个技能；分析在本地运行并返回代码证据。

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

- 文件依赖图、Symbol View、跨文件 Live Call Graph 与架构视图
- 声明式架构规则检查与 CI review gate（GitHub Action 可门禁 PR）
- MCP server 提供 25 个工具，默认输出紧凑 TOON 格式以省 token
- 支持 TypeScript/JavaScript、Vue 3、Svelte、Python、Rust 等多语言

## 适用场景

- 在 VS Code 中浏览并理解大型代码库的依赖结构
- 用架构规则约束团队代码的分层与导入边界
- 让 Claude Code、Copilot 等 AI 助手读取代码库图谱以辅助修改
- PR 合入前自动检查破坏性签名变更与循环依赖

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: Graph-It-Live analyzes imports, symbols, calls, cycles, unused exports, and change impact. Use it as a VS Code exte
> L83: The portable Agent Plugin bundles the MCP server and five skills. Install it, or the MCP server alone, with the cli
> L99: Full setup, the 25 MCP tools, the native Copilot tools, and ready-to-copy configurations: AI integrations.

## 星数曲线

```mermaid
xychart-beta
    title "magic5644/Graph-It-Live 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-12-02", "2026-12-04"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-01 63 → 2026-12-04 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a3f7634ff537` · [字段定义](../../DATASET.md)*
