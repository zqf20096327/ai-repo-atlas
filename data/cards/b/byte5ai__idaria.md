# byte5ai/idaria

⭐ 32 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/byte5ai/idaria) · [官网](https://idaria.ai) · 组织维护

**自托管的多人多智能体运行平台：团队自建自审计 Agent 团队**

面向专业团队的自托管多人 agentic OS：以频道形式让 Agent 团队与员工在同一共享上下文协作，由编排器将任务分派给专家 Agent 与插件工具。关键机制包括 Privacy Shield（数据源原始结果留在本地、仅向模型提供去标识摘要）、答案校验（核对金额/日期/票据引用并可拦截被驳斥的回答）、哈希链回执与调用栈追踪。通过 Docker Compose 部署（Postgres 等三个容器），自备 LLM key，当前为 public preview，1.0 前插件 API 之外的接口可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Privacy Shield：原始数据留在服务器，模型只收到去标识摘要
- 答案校验可 enforce 拦截含被驳斥声明的回答
- 哈希链回执与调用栈查看器逐步审计 Agent 运行
- Conductor 确定性工作流：持久化审批与崩溃恢复

## 适用场景

- 让 Agent 团队在本企业自有基础设施上处理真实客户数据
- 需要对 Agent 每一步操作留痕审计的合规场景
- 通过 Teams/Slack/Telegram 等渠道与团队共享同一批 Agent
- 用无代码 Builder 快速生成并安装自有 Agent 插件

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **idaria is a self-hostable, multiplayer agentic OS that makes AI dependable
> L36: - 🔌 **30 plugins in the hub**: Connect Microsoft 365, Google Workspace, Odoo, Confluence, GitHub, Dynamics CRM and 

## 星数曲线

```mermaid
xychart-beta
    title "byte5ai/idaria 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-30 32 → 2026-12-06 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `06d385a14adf` · [字段定义](../../DATASET.md)*
