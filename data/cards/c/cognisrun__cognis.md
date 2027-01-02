# cognisrun/cognis

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/cognisrun/cognis) · [官网](https://docs.cognis.run/) · 组织维护

**自托管的多智能体工作平台：让 Agent 执行、协作、产出可审阅成果**

以云原生架构自托管运行的多智能体平台，分为 controller 与 executor 两层：controller 管理用户、Agent、对话、工作流与路由，executor 在笔记本、家庭服务器或容器中运行 shell、真实浏览器、LSP 与 MCP 服务器。结果以带版本与评论的文档呈现（报告、仪表盘、微应用），工作流中仅在需要判断的步骤启动模型以控制 token 消耗。通过 Docker Compose 运行多个服务（含 Mnemory 记忆与 Intaris 护栏），以 BSL 1.1 许可发布，2030 年起转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- controller/executor 分离架构：决策与执行分离，工具在有工作处运行
- 工作流步骤可为确定性工具调用与 Python 程序，仅判断步骤启动 Agent
- 支持 OpenAI、Anthropic、OpenAI 兼容 API、LiteLLM 或 Ollama，带路由与故障转移
- Intaris 护栏服务审计工具调用并请求批准，Mnemory 提供长期记忆

## 适用场景

- 在自己基础设施上运行执行研究、写代码、定时工作流的 Agent
- 通过手机或桌面审阅 Agent 产出的报告与仪表盘
- 搭建多 Agent 协作团队并共享项目知识库
- 以本地模型控制 API 成本，按任务统计花费

## 场景标签

`多智能体` `工作流自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI agents that do real work, on your own infrastructure.** A self-hosted
> L44: - **Your models, costs under control.** OpenAI, Anthropic,
> L60: Cognis is not a minimal single-binary tool. It runs as a few services and is

## 星数曲线

```mermaid
xychart-beta
    title "cognisrun/cognis 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-10 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9e7e4738091a` · [字段定义](../../DATASET.md)*
