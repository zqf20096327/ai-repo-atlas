# zqiren/Orbital

⭐ 1,327 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/zqiren/Orbital) · [官网](https://orbital.top/) · 个人维护 · 中文 README

**把分散在各 CLI agent 的上下文统一管理为可复用资产的工作台**

Orbital 是一个本地运行的 agent 工作台：运行用户已安装并登录的 CLI agent（Claude Code、Codex、Cursor、Kimi Code 等），在同一会话中切换 agent 并继续工作，支持 agent 之间互相转交任务。每轮工作后把项目状态、决策、经验写入项目文件夹内的纯文本文件（PROJECT_STATE.md、DECISIONS.md、LESSONS.md 等），并做更新与归档，使上下文可被任何 agent 读取。提供 Tree/Orbit 可视化、Workbench 任务分发、定时任务、任务路由，自身也可作为 agent 通过 API key 驱动。提供 macOS/Windows 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话中切换 agent 并延续上下文，支持 agent 互相转交任务
- 每轮工作后以纯文本文件记录项目状态、决策与经验并自动更新归档
- 通过单一 MCP 服务器向 agent 提供登录过的连接器工具
- 完整保留每个会话记录到 orbital/sessions/

## 适用场景

- 在多个 CLI agent 之间切换而丢失项目上下文时
- 让一个 agent 请求另一个 agent 完成代码评审等协作任务
- 集中管理多个 agent 产出的项目记忆与文件

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Open-source context steward · Agent workbench Turns the context scattered across agents into your personal asset.
> L27: Orbital runs the agents already installed and signed in on your computer, on the plans you already pay for: Claude 

## 星数曲线

```mermaid
xychart-beta
    title "zqiren/Orbital 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 960 --> 1360
    line [993, 1002, 1005, 1008, 1095, 1114, 1119, 1127, 1174, 1185, 1191, 1195, 1197, 1199, 1207, 1243, 1288, 1301, 1304, 1310, 1321, 1322, 1325, 1326, 1327, 1327]
```

2026-11-17 993 → 2026-12-16 1,327（+334）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a6f5d9de6f1a` · [字段定义](../../DATASET.md)*
