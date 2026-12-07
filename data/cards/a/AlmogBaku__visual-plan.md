# AlmogBaku/visual-plan

⭐ 46 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/AlmogBaku/visual-plan) · 个人维护

**给 coding agent 用的技能：把一次变更设计做成可交互单页**

visual-plan 是一个 agent skill（入口 SKILL.md），指示 Claude Code、Codex 等 coding agent 把一次变更的设计写成单个自包含 plan.html：包含可点击缩放的目标设计地图、以表单控件呈现的待决策项、可交互 mockup、评论与编辑标注、审阅面板，以及 Send/Lock 流程；锁定后才进入实现计划。页面由 subagent 在独立上下文中构建，内容以 plan.yaml 数据形式书写并经 lint 检查。运行仅需 Node.js，js-yaml 已内嵌，无需 npm install。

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

- 输出单个自包含 plan.html，无构建、无框架、无外部请求
- 决策项以控件形式呈现，答案/评论/编辑经 Send 汇总为一条 markdown 回传给 agent
- 页面构建在 subagent 中完成，仅返回路径与待决策清单，不占用主会话上下文
- 内容按 ASD-STE100 简化技术英语规则 lint，含页体积增长告警

## 适用场景

- 在 Claude Code/Codex 会话中为一次代码变更生成交互式设计页
- 把散落在长文档里的开放决策集中成表单逐项回答
- 锁定设计后再让 agent 生成任务级实现计划
- 其他规划类 skill 调用它生成可交互简报页

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Skill
> L18: yours are buried on page 7. **visual-plan** is an agent skill that writes the design for one change as a
> L61: For Codex and other agents, clone it wherever your agent loads skills from. The entry point is `SKILL.md`.

## 星数曲线

```mermaid
xychart-beta
    title "AlmogBaku/visual-plan 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 21 --> 48
    line [23, 25, 26, 27, 28, 29, 40, 41, 42, 43, 46]
```

2026-11-08 23 → 2026-12-07 46（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b99581241731` · [字段定义](../../DATASET.md)*
