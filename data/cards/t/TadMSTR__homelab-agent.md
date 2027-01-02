# TadMSTR/homelab-agent

⭐ 50 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TadMSTR/homelab-agent) · 个人维护

**单服务器自托管多 Agent 平台参考构建：持久记忆与任务协作**

一个在单台服务器上运行 9 个常驻 AI agent 的参考构建文档：五个构建类 agent（sysadmin/developer/research/writer/security）加 doc-health、memory-sync 等通过任务队列协作、经 Matrix 通信，agent 平台自身也由这些 agent 构建。架构分三层：宿主机、约 95 个容器的 Docker 服务栈、基于 Claude Code 的多 agent 引擎；每个 agent 有清单控制的工具面（scoped-mcp 代理注入密钥）与三级持久记忆（qmd 语义检索 + OpenSearch 全文）。定位为参考文档，供自建者阅读架构与逐服务配置后复刻；需 Claude 订阅 + Anthropic API key，本地推理需 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个常驻 agent 经任务队列与 NATS 事件总线跨 agent 协作
- manifest 驱动的 scoped-mcp 工具代理，密钥由 OpenBao 注入、按 agent 限流与脱敏
- 三级持久记忆：qmd 语义检索 + OpenSearch 全文 + 结构化元数据查询
- 111 篇逐服务运维文档，Docker 栈附可复制的 .env.example

## 适用场景

- 在自己的服务器上复刻一套多 agent 协作平台
- 为自托管 agent 配置持久记忆与工具权限控制
- 参照部署顺序搭建可观测性与本地推理服务栈

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: A platform for running a team of AI agents on a single server. Nine resident agents — five build agents (sysadmin, d
> L13: This repo documents every piece of that stack and the decisions behind it. Use it as a reference to build your own.
> L69: This is the part that ties everything together. Nine resident agents run as scoped Claude Code projects, each with 

## 星数曲线

```mermaid
xychart-beta
    title "TadMSTR/homelab-agent 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 50]
```

2026-12-04 46 → 2027-01-02 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e28dc4c5c403` · [字段定义](../../DATASET.md)*
