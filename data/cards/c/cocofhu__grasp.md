# cocofhu/grasp

⭐ 357 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管工作台：可视化工作流管理多个编码 agent 并行开发**

自托管软件交付工作台，用户用一句话描述任务后可按两种方式运行：作为工作流（有限状态机画布上的多步流水线，含澄清、实现、测试与人工审批门）或 Solo 会话（单个 agent 独占沙箱）。实际编码由外部 agent CLI（Cursor、Claude Code、Codex 等 8 种）完成，Grasp 提供画布、沙箱（Docker/Kubernetes/E2B）、结构化产物、人工审批与 token 成本统计，通过 git clone 脚本拉取 GHCR 镜像部署，MIT 许可。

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

- FSM 画布工作流：success/failure/rollback 边、when 守卫、检查点与版本发布
- 人工门节点：审批或打回，无账号审查者可用一次性分享链接
- 8 种 agent CLI 接入，Docker/Kubernetes/E2B 沙箱经统一网关管理
- 结构化产物（spec/plan/测试结果/审查）经 Artifact MCP 版本化存储

## 适用场景

- 在画布上编排带澄清与人工审批的多步编码交付流程
- 多个项目并行运行编码 agent 并统一查看进度与开销
- 给无账号的审查者发一次性链接审查 agent 产出

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L35: **Grasp** is a self-hosted workspace for shipping software with coding agents. Describe a task in one sentence and 
> L37: Coding-agent CLIs do the work: **Cursor, Claude Code, Codex, CodeBuddy, Trae, OpenCode, DeepSeek Harness and Kimi C
> L66: Requirements: a **Linux** host with Git, Docker and Docker Compose (services use host networking).

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-13"]
    y-axis "stars" 352 --> 370
    line [369, 368, 369, 366, 368, 353, 354, 356, 357, 357]
```

2026-11-14 369 → 2026-12-13 357（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d95ea071841e` · [字段定义](../../DATASET.md)*
