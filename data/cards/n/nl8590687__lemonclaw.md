# nl8590687/lemonclaw

⭐ 60 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/nl8590687/lemonclaw) · [官网](https://lemonclaw.net/) · 个人维护 · 中文 README

**自托管的 AI 数字员工 agent，接入模型与工具执行任务**

自托管的 AI 数字员工运行时：将 OpenAI 兼容模型接入文件、网页、HTTP、Git、shell 等工具，通过终端、飞书、Webhook 与定时事件作为入口；以单一 SQLite 数据库持久化会话、记忆、任务等状态，支持 Skills、MCP 扩展及子 agent、条件路由、人工确认等工作流。需自行配置模型端点、API key 与外部搜索/邮件服务，shell 执行默认关闭。提供 Python 源码或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端/飞书/Webhook/定时事件四类入口
- 单一 SQLite 数据库持久化会话、记忆与任务
- Skills 与 MCP（Streamable HTTP/SSE/stdio）扩展机制
- 子 agent、条件路由、人工确认与恢复的多阶段工作流

## 适用场景

- 让 agent 检索网页、整理文件并汇总信息
- 在飞书中接收回复、发送文件并回答确认问题
- 保存偏好与事实供后续对话检索
- 定时任务或多 agent 多阶段工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: LemonClaw connects OpenAI-compatible models to file, web, shell, and scheduling tools, with persistent memory, Skil
> L31: |Workflows|Sub-agents, conditional routing, human confirmation, and recovery|
> L32: |Deployment|Python source or Docker; configure your model provider separately|

## 星数曲线

```mermaid
xychart-beta
    title "nl8590687/lemonclaw 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 51 --> 61
    line [52, 58, 59, 52, 60, 60]
```

2026-10-27 52 → 2026-11-29 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `14d068ee6120` · [字段定义](../../DATASET.md)*
