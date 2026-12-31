# stbenjam/skillsaw

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/stbenjam/skillsaw) · [官网](https://skillsaw.org/) · 个人维护

**为 AI 编码 agent 的配置文件做 lint 检查的工具**

skillsaw 是一个面向 AI 编码 agent 引导文件的 linter，覆盖 skills、plugins、指令文件（CLAUDE.md、AGENTS.md）、hooks 与 MCP 配置，跨多个 agent 生态做结构与兼容性校验，检测供应链风险（危险 hooks、未白名单 MCP 服务器、prompt injection、隐藏 Unicode），并按研究规则审查内容质量；支持确定性自动修复、基线机制、CI 集成及 GitHub/GitLab 集成，输出 text/JSON/SARIF/HTML 等格式。面向维护 agent 配置仓库的开发者，可本地、CI 或 agent 工作流内运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨多 agent 生态的结构与 schema 校验（SKILL.md、CLAUDE.md、AGENTS.md、hooks、MCP 配置）
- 供应链安全检查：危险 hooks、MCP 白名单、prompt injection 与隐藏编码载荷检测
- skillsaw fix 提供确定性自动修复，支持 baseline 渐进采纳
- 提供 CLI、GitHub/GitLab 集成与 SARIF/JSON/HTML 等输出格式

## 适用场景

- 在 CI 中检查 agent 配置文件的供应链风险
- lint 仓库中的 skills、hooks 与 MCP 配置
- 用 baseline 机制渐进清理既有问题

## 场景标签

 · 领域:AI 开发工具/agent 生态

## 证据(README 行号)

> L7: A linter for the files that steer AI coding agents.
> L74: - **Multi-ecosystem structure & compatibility:** schema, frontmatter, and manifest validation for Agent Skills (`SK
> L98: skillsaw works locally, in CI, and inside coding-agent workflows. It provides

## 星数曲线

```mermaid
xychart-beta
    title "stbenjam/skillsaw 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 72 --> 84
    line [73, 74, 76, 77, 78, 79, 80, 82, 83, 83]
```

2026-12-02 73 → 2026-12-31 83（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `27f56415e2a3` · [字段定义](../../DATASET.md)*
