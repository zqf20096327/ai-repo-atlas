# romene-dev/echo

⭐ 57 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/romene-dev/echo) · [官网](https://x.com/Romene_x) · 个人维护

**给 AI 编码代理安装名人/导师人格技能，审代码与规划**

Echo 是一个 agent skill：用户指定一位工程师、设计师、运动员或创始人（或自己团队的人），代理研究其访谈、写作与决策后构建一个带出处的「echo」人格，用于评审 PR、点评设计稿、制定计划、多角色讨论等。每条原则链接日期来源，echo 以纯 Markdown 文件夹存储在项目内，可导出 brief 到 CLAUDE.md/AGENTS.md。私人人物的 echo 仅基于用户提供的材料构建，不做网络搜索；音视频仅支持字幕/转写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于公开材料构建带日期来源链接的原则档案，而非名人语录
- 评审指向具体代码行/设计元素并给出修改建议
- 支持从用户自有材料（Slack 导出、评审评论、会议记录）构建私人 echo
- 原则可导出为 brief 供其他 agent 或 CLAUDE.md 使用

## 适用场景

- 让模拟人格按其真实工作原则评审我的 pull request
- 把某位导师的评审风格导出成 brief 交给我的 agent
- 用多人 echo 面板获取同意与分歧并存的意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: **Echo puts the thinking of the people you admire to work on your own tasks.** Name a great engineer, designer, athl
> L16: It runs inside your AI coding agent, right where you code, plan and research. You can also invent your own characte
> L112: |**Create an echo of [name]**|Researches their own words: beliefs, working principles, and how they speak.|

## 星数曲线

```mermaid
xychart-beta
    title "romene-dev/echo 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 62
    line [4, 16, 24, 26, 39, 44, 45, 46, 47, 48, 49, 50, 54, 56, 57, 57]
```

2026-12-03 4 → 2027-01-01 57（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2d76d6f0934c` · [字段定义](../../DATASET.md)*
