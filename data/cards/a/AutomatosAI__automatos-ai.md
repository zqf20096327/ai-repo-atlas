# AutomatosAI/automatos-ai

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AutomatosAI/automatos-ai) · [官网](https://automatos.app) · 组织维护

**自托管的多 Agent 编排平台：一个助手调度一队 AI 员工**

Automatos 定位为本地运行的 AI Agent 编排系统：用户与统一入口 Auto 对话，Auto 将任务路由给具备技能、工具与知识的专业化 Agent，产出报告、代码等 Deliverables。本地版通过 git clone 与 make up/docker compose 启动，栈内含 Postgres+pgvector、Redis、MinIO，无需账号或许可密钥；模型接入为自带密钥（OpenRouter、直连各厂商、NVIDIA 托管开源模型），应用集成经 Composio。支持把本机 Claude Code 订阅作为会话型 Agent 运行，托管版 beta 尚未开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一聊天入口 Auto 将请求路由到 Agent、工具或 Playbook
- 600+ 模型跨 7+ 提供商，经一个 provider registry 接入（自带密钥）
- 本地版含 RAG 知识库与 Knowledge Graph，数据留在自有基础设施
- 会话模式：本机 Claude Code/Codex/GitHub Copilot CLI 作为 Agent 运行时

## 适用场景

- 在自有机器上托管一队分工的 AI Agent 处理研究、写作、分析任务
- 把已有的 Claude Code 订阅纳入看板统一派发任务
- 通过 Composio 连接 1,500+ 应用做工作流自动化

## 场景标签

`多智能体` `AI 助手` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source AI Operating System
> L78: |A shell|**Auto** — one chat that routes your request to the right agent, tool or Playbook|
> L83: |Drivers|**1,500+ tools** through Composio and **600+ models across 7+ providers** through one provider registry|

## 星数曲线

```mermaid
xychart-beta
    title "AutomatosAI/automatos-ai 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06"]
    y-axis "stars" 70 --> 85
    line [71, 76, 77, 79, 80, 82, 83, 84, 84]
```

2026-11-06 71 → 2026-12-06 84（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2d0972dfbd51` · [字段定义](../../DATASET.md)*
