# Bes-js/Buttonkite

⭐ 6 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Bes-js/Buttonkite) · [官网](https://discord.gg/luppux) · 个人维护

**给编码 agent 的前端技能：设计、构建、审查与性能分析 Web UI**

Buttonkite 是面向编码 agent 的前端技能包：以 SKILL.md 作为路由器，按任务打开 17 个参考文档之一，覆盖视觉方向、响应式布局、组件与状态架构、可访问性与浏览器性能。提供五个工作流（design/build/refine/review/performance）、三个专项审查 agent 与本地检索数据库（80 风格、200 规则、150 配色等，BM25 排序，查询返回约 350-400 token 结果）。要求 Node.js 20+；声明 stack/react 数据为起点，版本细节需对照项目文档确认。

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

- SKILL.md 路由器按任务单次打开参考文档，控制 agent 读取量
- 本地检索数据库：80 风格/200 规则/150 配色，BM25 排序
- 五个前端工作流与三个专项审查 agent
- npm test 校验规则引用一致性与配色 WCAG AA 达标

## 适用场景

- 让编码 agent 设计并实现响应式落地页
- 审查变更中的状态 bug 与可访问性回归
- 分析 React 应用的性能瓶颈并验证修复效果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: Buttonkite is an agent skill for frontend work. It covers visual direction, responsive layout, component and state 
> L22: It is built around one idea: **the agent should read less and verify more.** `SKILL.md` is a small router. For a sc
> L94:  Any agent: npm CLI (Claude Code, Cursor, Codex, OpenCode, Gemini CLI, GitHub Copilot, and other Agent Skills tools

## 星数曲线

```mermaid
xychart-beta
    title "Bes-js/Buttonkite 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-02 3 → 2026-12-12 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `30f3781718eb` · [字段定义](../../DATASET.md)*
