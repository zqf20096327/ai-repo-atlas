# TAJD/projektor

⭐ 70 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/TAJD/projektor) · [官网](https://projektor-demo.tajdickson.workers.dev) · 个人维护

**给 AI agent 与人类共用的问题追踪器与 wiki，MCP 原生、自托管**

以 Cloudflare Worker（Hono、D1、KV、R2）形式部署到用户自己账号的问题追踪器与 wiki，全部能力通过 MCP 暴露（134 个工具、26 个领域），使 agent 能自行创建、流转和记录工作。协调机制内建于工作图谱：issue 租约与文件声明与工单同构，冲突事件被记录并在代码热力图中排序；人类侧保留 backlog、看板、史诗、冲刺、全文检索 wiki、流式指标与反馈组件等常规 Web 界面。部署后需前置 Cloudflare Access 再允许登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全功能经 MCP 暴露：134 个工具、26 个领域
- issue 租约与文件声明存于工单同一 schema，可 join 查询
- 拒绝/强制声明作为事件日志记录并生成代码热力图
- 单一 Cloudflare Worker 部署，无服务器无容器

## 适用场景

- 让多个 AI agent 认领和流转任务，人类在同一记录中协调
- 为分布式 agent 与 CI runner 提供可远程申请的租约机制
- 用看板/冲刺/wiki 管理项目并收集反馈

## 场景标签

`多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L18: and record work. It is an issue tracker and wiki with everything exposed over MCP
> L19: ( 134 tools across 26 domains ), so
> L20: the agent files, moves and documents the work itself. It runs as one Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "TAJD/projektor 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-12-19 70 → 2026-12-24 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `58775ec32996` · [字段定义](../../DATASET.md)*
