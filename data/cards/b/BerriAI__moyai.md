# BerriAI/moyai

⭐ 370 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管共享 AI 工作区：托管编码与连接服务类 agent 任务**

以单个镜像提供 API、coordinator、broker、worker 四个角色的自托管 agent 工作区：用户与 agent 对话、介入其工作、检查其虚拟计算机并保留文件与会话历史。架构上由 Pydantic AI/Harness 提供 agent 能力，Temporal 负责持久化执行，Modal 或 AWS Lambda MicroVM 提供 agent 运行环境，LiteLLM 接入模型。部署需自备 PostgreSQL、S3 兼容存储、HTTPS 域名、支持 Responses 的模型网关与 Modal 凭据，支持 Docker、Helm 与源码开发三种路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单镜像四角色部署，支持 Docker 与 Helm chart
- Temporal 持久化执行，可选外接 Temporal Cloud 或内置服务器
- agent 在 Modal 计算机或 AWS Lambda MicroVM 中执行
- 支持 swarm 团队、GitLab MR 工作流与 Slack 集成

## 适用场景

- 团队自托管共享的编码 agent 工作区
- 让 agent 在后台处理连接服务的长时任务
- 通过 GitLab/Swarm 组织多人 agent 协作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Moyai is a shared AI workspace for coding and connected-service tasks. Chat with
> L5: resulting files and history. Pydantic AI and Harness provide the agent; Temporal
> L19: Moyai runs as four roles from one image: the API, coordinator, broker and worker.

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 342 --> 371
    line [344, 347, 349, 350, 353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 369]
```

2026-11-17 344 → 2026-12-16 369（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `b7a626a0e947` · [字段定义](../../DATASET.md)*
