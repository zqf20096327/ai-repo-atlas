# oteam-ai/oteam

⭐ 31 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/oteam-ai/oteam) · [官网](oteam.ai) · 组织维护 · 中文 README

**团队共享的多用户多 Agent 自托管 AI 工作台**

自托管的团队 AI 工作台：管理员统一配置 OpenAI 兼容模型供应商（API key 保留在服务端），成员各自选择 agent（pi、codex、opencode）对话，配置、技能、MCP 服务器与知识库可发布至全团队并按用户隔离。内置技能市场（Agent Skills 标准）、离线 MCP 市场与凭证管理、本地 PageIndex 文档索引并附引用回答、按用户/模型/token 用量统计与月度配额，以及 bubblewrap/Docker 沙箱隔离工具调用执行。通过 npm CLI 安装运行，数据存放于 ~/.oteam。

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

- 多用户多 Agent：成员各自选 agent 对话，会话与文件按用户隔离
- 管理员统一配置 OpenAI 兼容模型供应商，密钥不出服务端
- 内置技能市场与 MCP 市场，支持团队共享与一键复制同事配置
- PageIndex 本地文档索引，回答附当前问题的检索引用

## 适用场景

- 为团队搭建统一入口的多 Agent 协作工作台
- 管理员集中管控模型密钥、用量与成员 token 配额
- 团队共享技能、MCP 服务器与知识库
- 在沙箱中安全运行 agent 工具调用

## 场景标签

`多智能体` `聊天机器人` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Enterprise agents built for teamwork. Multi-user & Multi-agent.**
> L53: - Ships with three agents: pi (Pi SDK), codex and opencode (CLI). The `AgentGateway` and `AgentAdapter` contract ma
> L58: - Admins configure OpenAI-compatible model providers once — API keys stay on the server, and members use the models

## 星数曲线

```mermaid
xychart-beta
    title "oteam-ai/oteam 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-12-16 29 → 2026-12-19 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1454ce65829c` · [字段定义](../../DATASET.md)*
