# TAJD/projektor

⭐ 71 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TAJD/projektor) · [官网](https://projektor-demo.tajdickson.workers.dev) · 个人维护

**自托管在 Cloudflare Workers 的 MCP 原生 issue 追踪与 wiki**

面向 AI agent 集群与人类协作者的任务管理工具：issue 追踪器与嵌套 wiki 全部通过 MCP 暴露（139 个工具、26 个域），agent 可自行建档、领取与记录工作；同时提供含看板、史诗、冲刺、全文搜索、流指标与反馈组件的普通 Web 应用。以单个 Cloudflare Worker（Hono、D1、KV、R2）部署在用户自己的账号中，无需服务器与容器，支持 CI runner 与远端机器上的 agent 通过 lease 领取任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue tracker 与 wiki 全量经 MCP 暴露（139 工具/26 域）
- 以单个 Cloudflare Worker 部署于用户自有账号，无服务器无容器
- issue lease 与文件 claim 记录在同一 schema，冲突事件被记录并在代码热力图中排序
- 支持远端机器上的 headless agent 用 workspace API token 接入

## 适用场景

- 为多个 AI agent 与人类建立共享的任务协调记录
- 自托管替代托管型项目管理工具
- 让 CI 与异地 agent 通过 lease 认领并推进 issue

## 场景标签

 · 领域:开发者工具/项目协作

## 证据(README 行号)

> L18: and record work. It is an issue tracker and wiki with everything exposed over MCP
> L20: the agent files, moves and documents the work itself. It runs as one Cloudflare Worker
> L33: - **You still run the project.** Backlog, kanban, epics, sprints, a nested wiki with

## 星数曲线

```mermaid
xychart-beta
    title "TAJD/projektor 星数(近 3 点)"
    x-axis ["2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-12-19 70 → 2027-01-02 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fea5464f169d` · [字段定义](../../DATASET.md)*
