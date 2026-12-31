# R0k1e/perdura-agent

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/R0k1e/perdura-agent) · [官网](https://r0k1e.github.io/perdura-agent/) · 组织维护 · 中文 README

**自托管个人 agent：等待文件/时间/决策后交付带回执的结果**

Perdura 是一个在本地运行的 CodeAct agent harness：用户下达一次任务后，它可在等待文件、定时事件或用户决策后继续执行，任务结束交付回执，记录请求、步骤、模型用量与成本。任务状态由运行时持久化，Host 中断后可从存储状态恢复。任务在操作系统沙箱中运行，敏感路径操作需用户批准，凭据以引用方式注入并脱敏。通过 Dashboard 连接模型订阅或兼容 API，支持 Telegram/飞书/微信通知与 MCP 服务器接入，macOS/Linux 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAct harness：运行时持久化任务状态，支持小时/天级等待后恢复
- 每个任务生成回执：请求、步骤、决策历史、时间与成本
- 操作系统沙箱执行与审批策略，凭据引用注入且输出脱敏
- 可导入 Claude Code/Codex 插件与技能，支持远程 MCP 服务器

## 适用场景

- 定时抓取价格并生成趋势图表发给用户
- 每天早上定时构建并刷新一个页面应用
- 整理下载目录并在删除前征求批准
- 通过 Telegram/飞书/微信远程接收 agent 提问与审批请求

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Perdura is an open-source agent that stays responsible for the work you hand
> L86: Perdura is a CodeAct harness: the model decides, and the runtime keeps the
> L101: The design and its evaluation are in the paper [*Perdura: The Model Decides,

## 星数曲线

```mermaid
xychart-beta
    title "R0k1e/perdura-agent 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-27", "2026-12-31"]
    y-axis "stars" 4 --> 14
    line [5, 7, 11, 12, 13, 13]
```

2026-12-09 5 → 2026-12-31 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `50d11124c335` · [字段定义](../../DATASET.md)*
