# hthoene/plainboard

⭐ 174 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hthoene/plainboard) · 个人维护

**自托管多智能体看板：代理团队构建并落地你的软件**

PlainBoard 是一个自托管的多智能体软件开发平台：用户在聊天或看板上提出需求，manager agent 拆解工单并分派给多个专用 agent，agent 在带 shell、sudo 与网络的容器中构建，完成的分支合并为一次检查运行（train），通过检查后自动合入 main。支持多人协作（角色/提及/共享订阅）、Ideas 便签、按语义搜索、MCP server 接入、远程 runner、以及用量与成本统计。部署依赖 Docker，数据库为 PostgreSQL（pgvector）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manager 规划工单、专用 agent 构建并通过一次检查运行自动合入 main
- 多人在同一项目协作：角色权限、@提及、共享 Claude/Codex 订阅
- agent 运行在独立容器中，PlainBoard 本体与密钥隔离在外且静态加密
- 本身是 MCP server，可从 Claude Desktop/Claude Code/Cursor 等客户端操作项目

## 适用场景

- 小团队通过对话与看板让 AI 代理团队完成软件需求
- 多人共享一个项目代理，按角色分工提交工单与决策
- 在自有服务器上用 API key 或订阅运行代理并统计成本与进度

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A team of AI agents that builds your software. You only talk to its manager. Your friends do too.**
> L5: You say what you want. A manager agent plans the work, specialised agents build it,
> L146:  and Codex work side by side, on API keys or on your subscriptions. Agents can also run on a model

## 星数曲线

```mermaid
xychart-beta
    title "hthoene/plainboard 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 114 --> 179
    line [119, 129, 138, 146, 160, 163, 164, 165, 166, 167, 168, 169, 170, 172, 174, 174]
```

2026-11-21 119 → 2026-12-20 174（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `24d0ce5ec604` · [字段定义](../../DATASET.md)*
