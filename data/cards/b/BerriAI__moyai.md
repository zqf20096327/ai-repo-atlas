# BerriAI/moyai

⭐ 362 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管共享 AI 工作区：对话式完成编码与连接服务任务**

Moyai 是一个自托管的共享 AI 工作区：用户与 agent 对话、引导其工作、回答其提问、查看其计算机并保留产生的文件与会话历史。架构上由 Pydantic AI 与 Harness 提供 agent，Temporal 提供持久化执行，Modal 或 AWS Lambda MicroVM 提供 agent 计算环境，LiteLLM 供给模型。单个镜像以 API、coordinator、broker、worker 四角色运行；部署前置要求 PostgreSQL、S3 兼容存储、HTTPS origin、Responses 能力的模型网关与 Modal 凭据。提供 Docker、Helm 与源码开发三种部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单镜像四角色（API/coordinator/broker/worker）部署
- Temporal 持久化执行 + Modal / AWS Lambda MicroVM 作为 agent 计算机
- 支持 Swarm 团队：持久成员、共享发现、Pause/Resume 与时间控制
- Lens tracing 将原生运行导出并与网关模型调用关联

## 适用场景

- 团队自托管一个共享的编码 agent 工作区并保留会话与文件
- 通过 Slack 与审批流接入 agent 协作流程
- 配合 GitLab 做 MR 工作流与代码评审

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Moyai is a shared AI workspace for coding and connected-service tasks. Chat with
> L6: runs durable execution, Modal or AWS Lambda MicroVMs provide its computer, and LiteLLM supplies models.

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 335 --> 362
    line [337, 338, 341, 342, 344, 347, 349, 350, 353, 354, 353, 355, 358, 359, 360, 360]
```

2026-11-08 337 → 2026-12-08 360（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `d239915acad4` · [字段定义](../../DATASET.md)*
