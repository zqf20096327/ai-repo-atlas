# cocofhu/grasp

⭐ 354 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管工作台：可视工作流管理多个编码 Agent 项目**

自托管的软件开发工作台，用一句话描述任务后以两种方式运行编码 Agent：FSM 画布上的多步工作流（澄清、实现、测试、人工门禁），或独立沙箱中的 Solo 会话。底层由 Cursor、Claude Code、Codex 等 8 个编码 Agent CLI 执行，Grasp 提供画布、Docker/Kubernetes/E2B 沙箱、审批与历史记录。架构为 Vue 3 前端 + Go 后端 + 沙箱网关，MIT 许可，部署在用户自己的基础设施上。要求 Linux 主机与 Docker Compose。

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

- FSM 画布工作流：agent/分支/人工门禁节点，success/failure/rollback 边与版本发布
- 8 个编码 Agent CLI 可选：Cursor、Claude Code、Codex、CodeBuddy、Trae、OpenCode、DeepSeek Harness、Kimi Code
- Docker、Kubernetes 或 E2B 三种沙箱，闲置沙箱自动保存与恢复
- 结构化产物（spec/plan/测试结果/review/HTML 预览）与按模型统计的 token 成本

## 适用场景

- 一句话任务到经人工审批的 PR/MR 交付
- 同时管理多个项目与并行运行的编码 Agent
- 需要人工审批门禁的 Agent 自动化开发流程

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L35: **Grasp** is a self-hosted workspace for shipping software with coding agents. Describe a task in one sentence and 
> L37: Coding-agent CLIs do the work: **Cursor, Claude Code, Codex, CodeBuddy, Trae, OpenCode, DeepSeek Harness and Kimi C
> L66: Requirements: a **Linux** host with Git, Docker and Docker Compose (services use host networking).

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02"]
    y-axis "stars" 352 --> 370
    line [364, 363, 364, 365, 362, 367, 368, 369, 368, 369, 366, 368, 353, 354]
```

2026-10-30 364 → 2026-12-02 354（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `11dbe3402c90` · [字段定义](../../DATASET.md)*
