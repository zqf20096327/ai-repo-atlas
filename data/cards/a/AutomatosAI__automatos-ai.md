# AutomatosAI/automatos-ai

⭐ 84 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/AutomatosAI/automatos-ai) · [官网](https://automatos.app) · 组织维护

**自托管 AI agent 操作系统：一个助手调度多 agent 团队产出交付物**

自托管的多 agent 运行平台：用户与单一助手 Auto 对话，由其路由给配备技能、工具与知识的专用 agent，产出报告、代码、内容等 Deliverables。技术栈含 FastAPI、Postgres+pgvector、Redis、MinIO，通过 `make up`（docker compose）本地启动，无需登录。模型自带 key（OpenRouter、OpenAI、Anthropic、DeepSeek、NVIDIA 托管开源模型等，600+ 模型跨 7+ 提供商），应用集成走 Composio（1500+ 工具，需自己的 Composio key）；支持把本机 Claude Code 会话作为 agent 运行时。另有托管版（beta 待开放）与 iPhone 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单聊天入口 Auto 将任务路由至多 agent 工作组，产出报告/代码等内容交付物
- 600+ 模型跨 7+ 提供商，自带 key；1500+ Composio 工具集成
- 会话模式：本机 Claude Code/Codex/GitHub Copilot CLI 作为 agent 运行时
- RAG 文档知识 + Knowledge Graph；本地版无遥测、无账号

## 适用场景

- 在本机搭建多 agent 团队自动产出报告与分析
- 把自己的 Claude Code 订阅纳入统一的 agent 看板管理
- 通过 Composio 让 agent 连接外部应用执行操作
- 用 Playbook 做可复用的多步自动化流程

## 场景标签

`多智能体` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L22: Automatos is an operating system for AI work. You talk to one assistant, **Auto**, and it hands the work to special
> L90: |**Local edition**|Clone the repo, set three secrets, `docker compose up`. No login, one workspace, one operator; P

## 星数曲线

```mermaid
xychart-beta
    title "AutomatosAI/automatos-ai 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 70 --> 85
    line [74, 71, 76, 77, 79, 80, 82, 83, 84, 84]
```

2026-10-30 74 → 2026-12-02 84（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7c5ab9d6c78d` · [字段定义](../../DATASET.md)*
