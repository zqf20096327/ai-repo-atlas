# BerriAI/moyai

⭐ 359 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管编码 agent 共享工作区：对话驱动后台任务并保留文件与历史**

Moyai 是一个自托管的共享 AI 工作区，用于编码与连接服务类任务：用户与 agent 对话、引导其工作、回答提问并检查其执行环境，产出文件与会话历史被保留。架构上由 Pydantic AI 与 Harness 提供 agent，Temporal 负责持久化执行，Modal 或 AWS Lambda MicroVM 提供计算环境，LiteLLM 供给模型。本地快速路径用 Docker 一键启动（自动管理 SQLite、加密存储与本地 Temporal），也支持团队级部署（PostgreSQL、S3 兼容存储）与源码开发。需要模型网关与 Responses 兼容模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker 本地快速启动，自动管理 SQLite、加密存储与本地 Temporal 开发服务器
- agent 在 Modal 计算机或 AWS Lambda MicroVM 中执行，支持完整 Linux 内核运行时
- 团队部署包含 API、coordinator、broker、worker 四容器与 Temporal 外接/内置两种模式
- Slack 集成、审批、恢复、GitLab MR 工作流与多 agent 团队（持久团队、共享发现、暂停/恢复）

## 适用场景

- 让 agent 在云端计算机里写代码、跑脚本并把产出文件下载下来
- 团队自托管共享 agent 工作区，保留会话、凭据与用量记账
- 接入 GitLab 做 MR 审查工作流
- 通过 Slack 与 agent 交互并按审批流程放行操作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Moyai is a shared AI workspace for coding and connected-service tasks. Chat with
> L5: resulting files and history. Pydantic AI and Harness provide the agent; Temporal

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 271 --> 367
    line [315, 279, 337, 338, 341, 342, 344, 347, 349, 350, 353, 354, 353, 355, 358, 359, 359]
```

2026-11-02 315 → 2026-12-05 359（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `74b05c4cf361` · [字段定义](../../DATASET.md)*
