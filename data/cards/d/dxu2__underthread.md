# dxu2/underthread

⭐ 3 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/dxu2/underthread) · 个人维护 · 中文 README

**给 Claude Code 用户的本地多 agent 团队仪表盘，人工一键审批产出**

本地优先的开源项目：在浏览器仪表盘与一个常驻 Claude Code 会话（steward）之上组织多个专家子 agent，把用户输入拆成卡片分派给队员，队员返回草稿、计划与文件，用户一键批准/驳回/回答追问。默认五名队员（steward/scout/hr/artist/smith），可从 29 个模板雇佣更多，成员定义存于 roster.json。依赖已登录付费 Claude 计划的 Claude Code（需 2.1.98+ 的 Monitor 工具），消耗用户自身配额，用量达 85% 排队、95% 暂停。纯 Python 标准库，macOS/Linux 运行，Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- steward 读取输入并拆成卡片，分派给专职子 agent，返回草稿待审批
- 纯 Python 3.10+ 标准库实现，无需 pip install
- 本地运行，用量配额 85%/95% 两级节流机制
- git clone 后 ./start 一条命令启动，另有无需 Claude Code 的 --demo 模式

## 适用场景

- 把研究、写作、计划类小任务丢进队列，回头一键审批草稿
- 让 agent 定时执行周计划、每日简报等循环任务
- 雇佣队员处理购物比价、旅行规划等日常事务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L17: **What it is.** Underthread is an open-source, local-first AI agent team for Claude Code: a dashboard plus a small 
> L67: |Claude Code, signed in to a paid Claude plan|Every teammate is a Claude Code subagent, and the work uses your plan

## 星数曲线

```mermaid
xychart-beta
    title "dxu2/underthread 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a667f6d10ee7` · [字段定义](../../DATASET.md)*
