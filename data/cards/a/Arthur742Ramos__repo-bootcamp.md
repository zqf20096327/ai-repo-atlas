# Arthur742Ramos/repo-bootcamp

⭐ 165 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**为开发者把任意 Git 仓库生成 Day 1 上手文档套件**

命令行工具：将 GitHub/GitLab/Bitbucket/Azure DevOps 或自托管 Git 仓库转换为新手上手文档套件，60 秒内生成 12+ 份 markdown 文档（BOOTCAMP.md、ARCHITECTURE.md、CODEMAP.md 等）。机制上结合确定性静态分析器与可选 AI agent（默认 Copilot SDK，可选 Codex/Claude Code/自定义本地命令），模型命名的路径需对照真实 checkout 验证；支持 --no-ai 完全离线模式运行全部分析器。提供 CLI、GitHub Action、本地 MCP server 与纯 ESM API。要求 Node.js 22.18+ 或 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结合确定性静态分析器与可选 AI agent 生成文档
- --no-ai 离线模式无需 token 即可运行全部分析器
- 本地 MCP server 暴露 repo_scan/repo_deps 等工具
- 多生态依赖提取：npm、Cargo、pip/Poetry、Go、.NET、Java

## 适用场景

- 新成员入职第一天快速了解仓库结构与上手任务
- 为编码 agent 生成 AGENTS.md/CLAUDE.md 上下文文件
- CI 中门控上手就绪度并导出 SARIF 安全扫描结果

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L29: **Repo Bootcamp** combines deterministic static analyzers with your choice of AI agent (Copilot SDK, Codex, Claude 
> L96: - **Offline deterministic mode (`--no-ai`)** — Generate full onboarding kits and run all standalone analyzers (`sca
> L124: `RUNBOOK.md`, `DEPENDENCIES.md`, `SECURITY.md`, `RADAR.md`, `IMPACT.md`, `METRICS.md` and `HEALTH.md` depend on th

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 164
    line [148, 149, 150, 151, 152, 154, 156, 157, 158, 159, 160, 161, 163, 163]
```

2026-12-04 148 → 2027-01-02 163（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a875c5edb625` · [字段定义](../../DATASET.md)*
