# cypress-io/ai-toolkit

⭐ 50 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cypress-io/ai-toolkit) · [官网](https://www.cypress.io) · 组织维护

**为 AI 编码工具提供 Cypress 专属技能与上下文的工具包**

Cypress 团队发布的开源 AI 技能集合：提供 6 个 SKILL.md 技能（编写/修复测试、解释与审查测试、文档检索、驱动 open-mode 会话、Cloud CLI 排查、Cloud MCP 工具引导），通过 MCP 服务器连接 Cypress Cloud 数据。面向使用 Claude、Cursor、GitHub Copilot 等 AI 编码工具的 Cypress 开发者，通过 Claude 插件市场安装，或用 npx/gh CLI 手动安装技能；Cursor 官方插件市场listing 尚在等待中，需克隆仓库本地安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 Cypress 专属技能覆盖测试编写、解释、文档检索与故障诊断
- Cypress Cloud MCP 服务器提供应用健康与稳定性数据访问
- 提供 Claude Connector、Cursor 插件、VS Code 扩展三种专属安装通道
- 支持任何接受自定义指令的 AI 工具

## 适用场景

- 让 AI 编码工具按 Cypress 惯例与最佳实践生成测试代码
- 团队内保持 AI 产出的测试风格一致
- 审查与诊断既有测试套件中的脆弱测试

## 场景标签

`代码生成` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L44: Skills are instruction sets your AI tool loads to apply Cypress-specific knowledge when generating or reviewing tes
> L48: - **`cypress-author`** — Improves how AI tools create, update, and fix Cypress tests. Use it when you're writing ne
> L101: This toolkit is for Cypress developers who use AI coding tools and want consistent, reliable output — not just cod

## 星数曲线

```mermaid
xychart-beta
    title "cypress-io/ai-toolkit 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-10", "2026-12-18"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-19 49 → 2026-12-18 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6de2ab6399b1` · [字段定义](../../DATASET.md)*
