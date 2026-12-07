# magic5644/Graph-It-Live

⭐ 64 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/magic5644/Graph-It-Live) · [官网](https://magic5644.github.io/Graph-It-Live/) · 个人维护

**面向开发者：将代码库可视化为依赖图，供 VS Code/CLI/AI 助手调用**

分析 TS/JS、Python、Rust 等项目的 imports、符号、调用、循环依赖、未使用导出与变更影响，提供 VS Code 扩展、独立 CLI（REPL、init、check-architecture、review-pr）与 MCP 服务器三种形态。通过 MCP 工具与 agent 插件接入 Claude Code、GitHub Copilot、Cursor 等客户端，输出默认使用紧凑 TOON 格式以减少 token。分析在本地运行并返回代码库证据；开发需 Node.js 22+，多语言支持范围不同（如 C#/Go/Java 无 Symbol View）。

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

- 文件依赖图、Symbol View、跨文件 Live Call Graph、架构视图与依赖结构矩阵
- graphit.architecture.json 声明架构规则，check-architecture 可在 CI 中做门禁
- MCP 服务器提供 26 个工具，配套 5 个技能的 agent 插件，支持多客户端接入
- review-pr 分析 Git diff 的破坏性签名、循环依赖等，并提供可复用 GitHub Action

## 适用场景

- 在 VS Code 中查看谁引用了某文件及跨文件调用关系
- 用声明式规则约束分层架构并在 CI 中拦截违规
- 让 Claude Code/Copilot 等 AI 助手通过 MCP 查询代码库结构
- PR 合并前审查变更对签名与依赖结构的影响

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: Graph-It-Live analyzes imports, symbols, calls, cycles, unused exports, and change impact. Use it as a VS Code exte
> L83: ## AI integrations

## 星数曲线

```mermaid
xychart-beta
    title "magic5644/Graph-It-Live 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-12-02", "2026-12-07"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-07 63 → 2026-12-07 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b845a26e4cf3` · [字段定义](../../DATASET.md)*
