# changkun/wallfacer

⭐ 118 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/changkun/wallfacer) · [官网](https://changkun.de/tools/wallfacer/) · 个人维护

**面向开发者的自治工程平台：聊天到规格到任务再到代码**

自治工程平台：在聊天中讨论想法，写成 spec 并拆分为任务，agent 在项目独立副本与分支上执行，其他 agent 审查结果，通过后合并推送；每一步都有开关，用户控制自主程度。开源、本地运行，使用用户已有的模型账号（Claude 订阅或 OpenAI API key 等），浏览器控制台选择工作目录，wallfacer doctor 检查配置。需 Git 与模型账号；未到 1.0，命令/设置/API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天→spec→任务的工程流程编排，每个任务由专属 agent 在独立分支执行
- agent 审查 agent 的结果，通过后自动合并推送，各步骤开关可控
- 本地运行，复用已有模型账号；wallfacer doctor 自检配置
- spec 可由 agent 拆分为相互依赖的任务，例程可定时启动任务

## 适用场景

- 把想法沉淀为 spec 并拆解为可执行任务由 agent 编码
- 多个任务并行进行且由其他 agent 审查代码
- 用例程与自动化实现定时启动、合并、重复任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: Wallfacer is an autonomous engineering platform. Agents write code faster than anyone can read it, so it brings the
> L15: It is open source and runs on your computer, with the accounts you already have: Latere, Claude, OpenAI, Grok Build

## 星数曲线

```mermaid
xychart-beta
    title "changkun/wallfacer 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2027-01-01"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-12-03 115 → 2027-01-01 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e50bfc050d01` · [字段定义](../../DATASET.md)*
