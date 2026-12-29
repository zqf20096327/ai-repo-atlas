# Mallikarjun-Roddannavar/playwright-agentic-automation

⭐ 13 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Mallikarjun-Roddannavar/playwright-agentic-automation) · 个人维护

**让 AI 编码代理按纪律做 Playwright QA 测试的规则与知识框架**

面向 AI 编码代理（如 Codex、Claude Code）的上下文工程仓库：通过本地 Markdown 知识库（codebase second brain）、AGENTS.md 项目规则和 SKILL.md 任务技能三类构件，引导代理理解功能、规划测试、按证据诊断失败并区分测试错误/应用缺陷/环境问题。附一套完整的 Playwright UI/API 示例框架，含 Page Objects、fixtures、可复用服务与 React/FastAPI 示例应用。无需模型密钥、向量库或托管服务；仓库本身的知识无自动新鲜度检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类构件：本地知识库、AGENTS.md 规则、SKILL.md 任务技能
- qa-safe-healing 技能约束失败诊断：保留证据后才允许修复测试
- 内置完整 Playwright UI/API 示例框架（Page Objects、fixtures、报告）
- 纯本地 Markdown，无需模型密钥、SDK 或托管服务

## 适用场景

- 让编码代理理解现有项目功能并评估测试覆盖缺口
- 测试失败时让代理先分类原因再决定是否修复断言
- 在自己的项目中套用 AGENTS.md/SKILL.md 知识沉淀模式

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L11: `playwright-agentic-automation` turns AI coding agents, such as Codex and Claude Code, into evidence-driven Playwri
> L34: |**Local second brain**|Saved explanations of features, architecture, tests, and decisions.|Understand a feature wi

## 星数曲线

```mermaid
xychart-beta
    title "Mallikarjun-Roddannavar/playwright-agentic-automation 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `55c7ed126795` · [字段定义](../../DATASET.md)*
