# Raven-Scout/Scout

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Raven-Scout/Scout) · [官网](https://raven-scout.github.io/Scout/) · 组织维护

**定时读取工作工具并交叉核对，给个人产出带出处的简报与知识库**

Scout 以定时 Claude Code 会话形式在本机运行，读取 Slack、邮件、日历、工单、PR 等连接的工具，相互核对后写入本地 `~/Scout` 的 Markdown 知识库（git 提交可回溯），每日生成带来源链接的待办清单；每条记录带置信标签与隐私标记，多个 agent 可通过 CLI 或自托管 MCP 服务器按各自权限视图查询。依赖用户自己的付费 Claude 计划，无 Windows 支持，实验与研究线程需用户逐项批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时读取多工具并交叉核对，输出带来源与置信标签的每日简报
- 知识库为本地 Markdown + git，每次运行为可回滚提交
- 自托管 MCP 服务器与 scoutctl CLI，供 agent 按隐私视图查询
- Lab 长期研究线程与 Changes 页自改指令的审查/撤销

## 适用场景

- 每天早上获得一份标注来源可靠度的待办清单
- 把分散在 Slack/邮件/工单里的信息汇总成可查询的知识库
- 让多个 agent 在受控隐私视图下读取同一份本地知识库
- 让 AI 持续推进自己批准的长期研究问题

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Scout is an open-source knowledge layer above your agents' memory. On a schedule, it reads your work tools with your
> L35: Scout runs as a handful of short, scheduled Claude Code sessions on your own machine. Each one reads what changed i
> L200: Scout is the engine behind and across your agents: a knowledge graph and query layer above any one agent's memory,

## 星数曲线

```mermaid
xychart-beta
    title "Raven-Scout/Scout 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `f8cef34c00ac` · [字段定义](../../DATASET.md)*
