# AdrianSilvadoNascimento/guider

⭐ 11 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/AdrianSilvadoNascimento/guider) · [官网](https://www.npmjs.com/package/@adrianfsf/guider) · 个人维护

**为 Claude/Codex 等编码 Agent 生成并强制执行工程规范的开源技能**

以 SKILL.md 形式分发的开发规范工具：通过 /guider init 研究代码库并访谈开发者，生成 AGENTS.md 等标准文档，并搭建 linter、hooks、CI 等强制门禁；提供 /guider audit 只读检查代码与规范的偏差，/guider fix 按风险等级应用修复，/guider spec 生成 OpenAPI/Swagger 文档并在 CI 门禁漂移。v2 引入 Agent hooks 在编码 Agent 工作时实时强制规则，含安全检查（IDOR、注入等）、代码图影响分析和 7 天发布隔离期机制。同一技能无需转换即可在 Claude 与 Codex/ChatGPT 中使用。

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

- /guider init 生成标准文档并搭建 linter/hooks/CI 门禁
- Agent hooks 在 Claude Code 与 Codex 中工作过程实时强制规则
- 安全优先：IDOR、注入、会话与竞态定为高严重级并附负面测试
- 代码图进行影响、循环与分层分析以界定修改波及范围

## 适用场景

- 为编码 Agent 建立并持续维护项目工程规范
- 防止 Agent 生成代码时泄露密钥与环境变量
- 在既有仓库以 warn-only 模式渐进推行规范
- 从代码生成并门禁 OpenAPI/Swagger 文档

## 场景标签

 · 领域:AI 开发工具/工程治理

## 证据(README 行号)

> L8: **One skill that writes your engineering standards down, wires machines to enforce them, and holds the line on every
> L73: |**`/guider init`**|Studies the repo, interviews you about what it can't infer, writes the standards down and scaff
> L80: - **Agent hooks.** Rules are enforced *while the agent works* in Claude Code and Codex, not only at review time.

## 星数曲线

```mermaid
xychart-beta
    title "AdrianSilvadoNascimento/guider 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-02 11 → 2026-12-03 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `38d9b84f5a80` · [字段定义](../../DATASET.md)*
