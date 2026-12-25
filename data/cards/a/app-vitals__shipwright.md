# app-vitals/shipwright

⭐ 19 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/app-vitals/shipwright) · [官网](https://shipwrightharness.com) · 组织维护

**为 Claude Code 提供自主编码流水线的开源插件与云端 agent**

Shipwright Harness 包含两部分：可部署到 GitHub Actions 或自托管环境的自主编码 agent，以及基于 Claude Code 插件实现的编码系统。工作流按 PRD 撰写、任务规划、执行构建、PR 审查、合并发布五个阶段推进，各阶段产出可被下一阶段消费的产物，任务存于共享任务队列。提供插件安装（Claude Code 与 Codex）、单容器 Docker 试用、Kubernetes Helm 部署三条路径，并可通过 Slack 应用交互。Quickstart 要求 Claude Code、Docker、gh、git、Bun。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan → build → review 流水线：PRD、任务队列、构建、策略化 PR 审查
- 插件同时适配 Claude Code 与 Codex 两类运行环境
- 任务存储为共享队列，多 agent 可共同查询与执行
- 内置指标面板：任务吞吐、CI 首次通过率、审查判定等

## 适用场景

- 在本地 Claude Code 中把功能想法走完规划到已审查 PR 的流程
- 为团队部署常驻 agent 持续处理任务队列
- 通过 Slack 与部署的编码 agent 交互

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source autonomous software factory for Claude Code.** A deployable cloud agent and the autonomous coding
> L68: - **The agent** — deploy it to your cloud (GitHub Actions or self-hosted). It does autonomous coding on your codeba

## 星数曲线

```mermaid
xychart-beta
    title "app-vitals/shipwright 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-17", "2026-12-21", "2026-12-25"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-26 16 → 2026-12-25 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbf93cebdd8e` · [字段定义](../../DATASET.md)*
