# Arthur742Ramos/repo-bootcamp

⭐ 157 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Arthur742Ramos/repo-bootcamp) · 个人维护

**CLI 工具：把 Git 仓库转成新成员 Day 1 上手文档包**

基于 Microsoft Copilot SDK 与确定性静态分析器，将 GitHub/GitLab/Bitbucket/Azure DevOps/自托管 Git 仓库生成 12+ 份互联、带证据校验的上手文档（架构图、依赖图、入门任务等），60 秒内完成；模型输出的路径逐条对照真实 checkout 校验。支持 `--no-ai` 完全离线运行全部独立分析器、本地 MCP server 供编码 agent 查询、GitHub Action 门禁与 SARIF 导出。需 Node.js 22.18+，AI 模式需 Copilot SDK 访问。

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

- Agentic 探索 + Zod 校验：模型命名的路径逐一对照真实 checkout 并附源码摘录
- 离线确定性模式 --no-ai，无需 Copilot token 即可生成完整文档包
- 本地 MCP server 暴露 repo_scan/deps/impact 等 8 个工具
- 多生态依赖解析（npm/Cargo/pip/Go/.NET/Java）与 monorepo 支持

## 适用场景

- 新成员入职第一天快速获得仓库架构与上手文档
- 为编码 agent 生成证据校验过的 AGENTS.md / copilot-instructions.md
- 在 CI 中以 GitHub Action 门禁把控上手就绪度并导出 SARIF

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L29: **Repo Bootcamp** uses the Microsoft Copilot SDK and deterministic static analyzers to turn a repository into an in
> L44: - **Agentic exploration + Zod validation** — Copilot SDK explores the repository with bounded file/search tools, ve
> L47: - **Local MCP server (`bootcamp mcp`)** — Expose deterministic onboarding tools over stdio JSON-RPC so Copilot, VS 

## 星数曲线

```mermaid
xychart-beta
    title "Arthur742Ramos/repo-bootcamp 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 140 --> 158
    line [141, 144, 145, 147, 148, 149, 150, 151, 152, 154, 156, 157, 157]
```

2026-11-25 141 → 2026-12-24 157（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b8d6849f3729` · [字段定义](../../DATASET.md)*
