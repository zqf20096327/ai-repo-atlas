# alberttao-feizao/boss-auto-greet

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/alberttao-feizao/boss-auto-greet) · 个人维护 · 中文 README

**给 AI Agent 用的求职投递技能：按条件在招聘平台自动打招呼**

一个供 AI Agent 加载的 Skill（Python，基于 DrizzlePage 类浏览器自动化标签），装入支持 Skill 的 Agent 后，用户用一句话描述求职条件，技能解析并回读确认，再通过浏览器自动化在 BOSS 直聘/猎聘上抓取岗位、按薪资底线等规则过滤、列表确认后逐个发送平台内已配置的招呼语。内置 29 个岗位的搜索词，分批投递、随机间隔、本地记录已投结果去重，遇验证码/限流即暂停报告。前置需要 Python 3.10+、Chrome/Edge 及可登录的平台账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话解析求职条件并回读确认后执行
- 内置 29 个常用岗位的搜索词与标题规则
- 分批抓取即投，批量发送带 4-7 秒随机间隔
- 本地记录投递结果，重复运行只补漏；遇验证码/限流暂停

## 适用场景

- 让 Agent 代我在 BOSS 直聘按条件筛选并打招呼投递
- 同时投 BOSS 直聘和猎聘两个平台
- 自动过滤薪资低于底线或要求我不会的语言的岗位

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  一个给 AI Agent 用的 Skill，帮你在 BOSS 直聘 & 猎聘上按条件打招呼投递。
> L15: |这个仓库是一个 **Skill**，给 AI Agent 用的。装进 WorkBuddy、Claude Code、Code Blocks 这类支持 Skill 的 Agent 之后，你跟它说清楚想找什么工作、想投哪些平台（**B

## 星数曲线

```mermaid
xychart-beta
    title "alberttao-feizao/boss-auto-greet 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9436b7e37598` · [字段定义](../../DATASET.md)*
