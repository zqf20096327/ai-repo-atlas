# stbenjam/skillsaw

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/stbenjam/skillsaw) · [官网](https://skillsaw.org/) · 个人维护

**AI 编码代理配置文件的 linter：检查 skills/hooks/MCP 配置**

面向 AI 编码代理的配置文件 linter，覆盖 skills（SKILL.md）、插件、指令文件（CLAUDE.md/AGENTS.md）、hooks 与 MCP 配置，跨多个代理生态校验结构（schema、frontmatter、manifest），检测供应链风险（危险生命周期钩子、未列入白名单的 MCP 服务器、prompt 注入、隐藏编码载荷），并按研究指南审查内容质量。提供 skillsaw fix 确定性自动修复、baseline 渐进采纳、CI 集成与多种输出格式（JSON/SARIF/HTML 等），并输出字母等级报告卡。以 PyPI 包分发，可用 uvx 免安装运行。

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

- 跨多个代理生态的结构与兼容性校验（SKILL.md、插件、MCP 配置等）
- 供应链安全检查：危险 hooks、MCP 白名单、prompt 注入与隐藏载荷检测
- skillsaw fix 提供确定性自动修复，baseline 支持只拦截新增问题
- 支持 CI 集成与 JSON/SARIF/HTML/Code Climate 输出格式

## 适用场景

- 为使用 skills/插件/MCP 的代理仓库做配置质量检查
- 在 CI 中拦截供应链风险（如 curl|sh 钩子、未审 MCP 服务器）
- 渐进式治理存量配置，通过 baseline 只关注新增违规

## 场景标签

 · 领域:开发者工具/代码与配置质量

## 证据(README 行号)

> L7: A linter for the files that steer AI coding agents.
> L62: - **Multi-ecosystem structure & compatibility:** schema, frontmatter, and manifest validation for Agent Skills (`SK
> L86: skillsaw works locally, in CI, and inside coding-agent workflows. It provides

## 星数曲线

```mermaid
xychart-beta
    title "stbenjam/skillsaw 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 67 --> 75
    line [69, 68, 71, 70, 72, 73, 74, 73, 74, 74]
```

2026-11-02 69 → 2026-12-05 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a0d5969b6f48` · [字段定义](../../DATASET.md)*
