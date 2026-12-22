# KazmaAI/kazma

⭐ 11 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/KazmaAI/kazma) · [官网](https://kazma.ai/) · 组织维护

**自托管个人 AI 助手：可记忆、行动前先请求批准**

以 Python 实现的开源自托管 AI agent，提供研究、写作、编码、邮件日历管理、X 发帖、知识库与深度研究等功能，覆盖 Web、TUI、CLI、WhatsApp、Telegram、Discord、Slack 多渠道接入。关键机制包括：风险动作的统一批准注册表、带时间维度且可纠正的记忆（Neo4j 记忆图）、多 agent swarm 编排（6 种分发模式）、35 家模型供应商列表与本地模型支持。需要 Git 与至少一个模型（云 API key 或本地模型）；更新需按指定命令，避免裸 uv sync 或从 PyPI 按名安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 风险动作（写文件/执行命令/发消息/发帖）统一批准门控，未分类工具默认拦截
- 可查看、可纠正的记忆：记录说出与有效时间，每条回答显示所用记忆
- 35 家供应商一个列表，支持 Ollama/LM Studio 本地模型与任意 OpenAI 兼容端点
- Web、TUI、CLI、WhatsApp、Telegram、Discord、Slack 接入同一 agent，支持按聊天选模型并显示成本

## 适用场景

- 自托管一个记住个人偏好的日常助理，管理邮件、日历与提醒
- 通过 WhatsApp/Telegram 等聊天应用随时与同一 agent 对话并审批操作
- 用本地模型运行，让聊天与记忆数据留在本机
- 搭建英文/阿拉伯语双语环境，处理阿拉伯语文档与语音

## 场景标签

`AI 助手` `RAG` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **Open-source, self-hosted AI agent that remembers you & asks before it acts. English & Arabic as equals. Any model
> L204: **Approval before risky actions.** Writing files, running commands, sending
> L270: **Any model, even local.** 35 providers in one list (OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "KazmaAI/kazma 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-14 11 → 2026-12-22 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `00fe09815201` · [字段定义](../../DATASET.md)*
