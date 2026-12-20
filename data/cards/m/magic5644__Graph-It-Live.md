# magic5644/Graph-It-Live

⭐ 64 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/magic5644/Graph-It-Live) · [官网](https://magic5644.github.io/Graph-It-Live/) · 个人维护

**代码依赖图分析工具：VS Code/CLI/MCP 供 AI 助手调用**

分析代码库的导入、符号、调用、循环依赖、未用导出与变更影响，提供文件依赖图、Symbol View、Live Call Graph、架构视图与依赖结构矩阵。可用作 VS Code 扩展、独立 CLI，或作为 MCP/原生工具提供方接入 GitHub Copilot、Claude Code 等 AI 客户端。分析在本地运行并返回代码库证据；支持 `graphit.architecture.json` 声明规则、CI 检查与 PR 审查门禁。支持 TypeScript/JavaScript/React/Vue/Svelte/Python/Rust/C#/Go/Java/GraphQL 等语言。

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

- 文件依赖图、Symbol View、Live Call Graph 与架构视图（含 DSM）
- MCP server 提供 26 个工具，接入 Copilot/Claude Code/Cursor/Codex/Windsurf/Antigravity 等客户端
- 架构规则声明与 `check-architecture`/`review-pr` CI 门禁，附可复用 GitHub Action
- MCP 工具默认输出紧凑 TOON 格式以减少 token 用量

## 适用场景

- 在 VS Code 中以图形方式查看项目的依赖与调用关系
- 让 AI 助手通过 MCP 查询代码依赖与变更影响
- 在 CI 中用架构规则与 PR 审查门禁约束代码结构
- 检测循环依赖、未用导出与未用依赖

## 场景标签

`代码审查` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L14: Graph-It-Live analyzes imports, symbols, calls, cycles, unused exports, and change impact. Use it as a VS Code exte
> L45: ### MCP server and AI assistants
> L101: Full setup, the 26 MCP tools, the native Copilot tools, and ready-to-copy configurations: AI integrations.

## 星数曲线

```mermaid
xychart-beta
    title "magic5644/Graph-It-Live 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-20"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-21 63 → 2026-12-20 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2792a0351cc6` · [字段定义](../../DATASET.md)*
