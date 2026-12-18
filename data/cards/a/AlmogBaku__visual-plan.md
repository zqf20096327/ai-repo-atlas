# AlmogBaku/visual-plan

⭐ 47 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AlmogBaku/visual-plan) · 个人维护

**给编码 agent 用户的技能：把变更设计写成单页可交互 HTML 方案**

一个面向 Claude Code、Codex 等编码 agent 的 Agent Skill，将一次变更的设计写成单个自包含 HTML 页面：可缩放的设计地图、待决事项以控件呈现、可选中的批注与红线编辑、审查面板，以及发送/锁定两态机制；锁定后才进入实现计划。agent 通过子代理生成 plan.yaml 并由 Node.js 打包器做 lint 与合成，产出无需构建、无依赖的 plan.html。安装需 skills CLI 或克隆到 agent 技能目录，仅需 Node.js。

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

- 可缩放设计地图 + 决策控件 + 发送/锁定两态机制
- 子代理生成页面，不占用主会话上下文
- 输出单个自包含 plan.html，无构建无框架
- 内置 ASD-STE100 简化技术英语 lint 与页面体积检查

## 适用场景

- 在 agent 会话中为一项变更生成交互式设计稿并逐项回答决策
- 评审 agent 给出的方案：批注、红线编辑、锁定后再进入实现计划
- 为代码评审者生成一次可读的变更简报（--reviewer 输出）

## 场景标签

 · 领域:开发工具/agent 技能

## 证据(README 行号)

> L5: Agent Skill
> L18: yours are buried on page 7. **visual-plan** is an agent skill that writes the design for one change as a
> L56: > The pack needs only Node.js. There is nothing to `npm install`: the one parser it uses (js-yaml) is vendored.

## 星数曲线

```mermaid
xychart-beta
    title "AlmogBaku/visual-plan 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-18"]
    y-axis "stars" 25 --> 49
    line [27, 28, 29, 40, 41, 42, 43, 46, 47, 47]
```

2026-11-19 27 → 2026-12-18 47（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bc62ff284626` · [字段定义](../../DATASET.md)*
