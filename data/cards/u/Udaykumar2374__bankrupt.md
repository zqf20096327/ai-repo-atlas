# Udaykumar2374/bankrupt

⭐ 3 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Udaykumar2374/bankrupt) · 个人维护

**给 AI 应用开发者的 agent 技能：找出可被单用户无限触发的付费 API 调用并计价**

以 Claude Code / Codex 技能形式运行的代码审计工具：确定性扫描器解析 Next.js/Express 项目，找出无登录、无每用户限额、无界循环、无上限重试、无输出上限或浏览器暴露 provider key 的付费 AI 调用，按提供商公开价格计算最坏成本并分级为 Confirmed/Needs review，agent 只复核扫描器无法判定的项。README 自述其漏报率高（156 处报告 36%），明确不可作为安全检查；提供 .bankrupt.json 配置守卫、定价假设与套餐对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性扫描器不用 LLM，基于 TypeScript 编译器解析代码
- 6 类泄漏规则（BK001-BK009），对应 OWASP LLM06:2026 Unbounded Consumption
- agent 仅复核扫描器标记的 review 项，且不增删或改评级 findings
- 支持 --explain/--json/--html 输出及 .bankrupt.json 自定义守卫与用量假设

## 适用场景

- 检查 Next.js 应用中可被匿名用户无限触发的付费 AI 调用
- 评估单用户最坏情况 API 成本与订阅套餐的差距
- 在 agent 会话中生成成本风险报告并逐项确认

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Bankrupt finds the paid AI calls in your app that one user can trigger without limit (no sign-in, no per-user limit,
> L29: npx skills add Udaykumar2374/bankrupt
> L42: 1. **The scanner reads the code.** It is deterministic and uses no LLM. It parses the project with the TypeScript c

## 星数曲线

```mermaid
xychart-beta
    title "Udaykumar2374/bankrupt 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd4449b1ca30` · [字段定义](../../DATASET.md)*
