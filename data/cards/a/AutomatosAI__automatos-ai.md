# AutomatosAI/automatos-ai

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AutomatosAI/automatos-ai) · [官网](https://automatos.app) · 组织维护

**自托管的多智能体运行平台：一个助手调度一支 AI 代理团队**

以'AI 操作系统'形态组织的多智能体平台：用户通过 Auto 助手对话，请求被路由到带有技能、工具与知识的专业化 agent，产出报告、代码、内容等 Deliverables。本地版通过 git clone 与 docker compose 运行，Postgres+pgvector、Redis、MinIO 在栈内；模型与 Composio 工具均自带 key，600+ 模型经 provider registry 接入，支持把本机 Claude Code/Codex/Copilot CLI 会话作为 agent 运行时；含 RAG、知识图谱、Playbook、Marketplace 与语音输入。Hosted 版（2026-11 beta）与企业版在建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Auto 助手对话路由到多个专职 agent，产出 Deliverables
- 600+ 模型跨 7+ 提供商接入，1,500+ Composio 工具（自带 key）
- 本机 Claude Code 订阅可作为 agent 运行时（session mode）
- 本地版 Apache-2.0 全量功能，无账号与许可证要求

## 适用场景

- 在自己机器上自托管一支执行报告/内容/分析任务的 agent 团队
- 把已有 Claude Code 订阅纳入统一管理的 agent 编排
- 通过 Composio 让 agent 连接 1,500+ 应用并执行多步骤 Playbook
- 用 RAG 与知识图谱管理文档并供 agent 检索使用

## 场景标签

`多智能体` `AI 助手` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L22: Automatos is an operating system for AI work. You talk to one assistant, **Auto**, and it hands the work to special
> L92: |**Local edition**|Clone the repo, set three secrets, `docker compose up`. No login, one workspace, one operator; P

## 星数曲线

```mermaid
xychart-beta
    title "AutomatosAI/automatos-ai 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 78 --> 87
    line [79, 80, 82, 83, 84, 85, 86, 86]
```

2026-11-18 79 → 2026-12-17 86（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3b758e9c964a` · [字段定义](../../DATASET.md)*
