# DGTSAlight/learning-assistant

⭐ 3 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DGTSAlight/learning-assistant) · 个人维护 · 中文 README

**让 AI Agent 承担任务驱动式辅导的学习技能包**

一个以 SKILL.md 为入口的 Agent Skill：安装到 Claude Code、Codex、Cursor 等 agent 的技能目录后，agent 会按既定流程与你确认一个可验收的学习目标、用诊断性问题定位薄弱点、只补目标所需内容，并通过让你动手作答来检验理解。每次学习留下 Markdown 状态笔记与单文件 HTML 复习页，笔记记录真实错误并用于后续复习题；支持会话中途命令、深度分级与进度保存/恢复。可选工具（HTML 渲染、matplotlib、Obsidian）均有纯 Markdown 回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 诊断式提问定位夹生处，只补目标所需的知识缺口
- 留下 notes/ 状态笔记与 review/ 单文件 HTML 复习页，错误记录转为复习题
- 支持 skip、deeper/lighter、save state 等会话中途命令与跨会话恢复
- 复习页离线本地判分，进度存于浏览器 localStorage

## 适用场景

- 考前几天集中补习并只求通过
- 学过但一直没掌握的概念反复出错时
- 让 agent 逐行讲解一段没写过的代码
- 生成可反复打开的离线复习页回顾错题

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L3: An Agent Skill for learning one specific thing, fast. It agrees a goal you can actually check,
> L152: Copy the block below into your agent (Claude Code, WorkBuddy, Codex, Cursor, Gemini CLI, …). It
> L217: ├── SKILL.md                          metadata, core loop, selection table, resource index

## 星数曲线

```mermaid
xychart-beta
    title "DGTSAlight/learning-assistant 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7f04968f6229` · [字段定义](../../DATASET.md)*
