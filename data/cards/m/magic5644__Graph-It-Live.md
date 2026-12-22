# magic5644/Graph-It-Live

⭐ 64 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/magic5644/Graph-It-Live) · [官网](https://magic5644.github.io/Graph-It-Live/) · 个人维护

**以依赖图分析代码库的 VS Code 扩展、CLI 与 MCP 工具提供者**

Graph-It-Live 解析代码库的 imports、符号、调用关系、循环依赖、未使用导出与变更影响，提供文件依赖图、Symbol View、跨文件 Live Call Graph 与架构视图（依赖结构矩阵、架构规则门禁）。交付形式为 VS Code 扩展、独立 CLI（npm 安装）以及 MCP 服务器，可被 Claude Code、GitHub Copilot、Cursor 等客户端作为工具调用，输出默认采用紧凑 TOON 格式以降低 token 消耗。分析在本地运行并返回来自代码库的证据；支持 TypeScript/JavaScript、Python、Rust、C#、Go/Java 等语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件依赖图、Symbol View 与跨文件 Live Call Graph（深度 1-5）
- graphit.architecture.json 架构规则声明与 CI 门禁 check-architecture
- MCP 服务器暴露 26 个工具，供 Claude Code/Copilot/Cursor 等 AI 客户端调用
- review-pr 对 Git diff 做破坏性签名、循环依赖等审查并可由 GitHub Action 拦截 PR

## 适用场景

- 在 VS Code 中浏览项目的依赖图、调用链与循环依赖
- 用架构规则约束分层并在 CI 中拦截违规导入
- 让 AI 编码助手通过 MCP 查询代码结构与变更影响
- PR 合并前审查签名破坏与死代码风险

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L14: Graph-It-Live analyzes imports, symbols, calls, cycles, unused exports, and change impact. Use it as a VS Code exte
> L85: The portable Agent Plugin bundles the MCP server and five skills. Install it, or the MCP server alone, with the cli
> L101: Full setup, the 26 MCP tools, the native Copilot tools, and ready-to-copy configurations: AI integrations.

## 星数曲线

```mermaid
xychart-beta
    title "magic5644/Graph-It-Live 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-23 63 → 2026-12-22 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3e1a2b9075e6` · [字段定义](../../DATASET.md)*
