# oteam-ai/oteam

⭐ 35 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/oteam-ai/oteam) · [官网](oteam.ai) · 组织维护 · 中文 README

**团队自托管多 Agent 工作台：共享技能、MCP 与知识库**

oteam 是一个可自托管的多用户多 Agent 工作平台：管理员统一配置 OpenAI 兼容的模型提供商，成员按用户隔离地与 pi、codex、opencode 等 Agent 对话。平台集中管理技能（遵循 Agent Skills 标准，内置技能市场）、MCP 服务器（离线市场加团队共享）、知识库（本地 PageIndex 索引、带引用回答），并记录每用户的 token 用量与月度配额。Agent 工具调用在 bubblewrap 或 Docker 沙箱中执行。安装需 Node.js >= 20，通过 npx 运行或源码构建。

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

- 管理员统一配置 OpenAI 兼容模型提供商，API 密钥留在服务端
- 技能、MCP 服务器与知识库可发布为团队共享，按用户隔离会话与文件
- 按用户/提供商/模型记录 token 用量并支持月度配额
- 工具调用在 bubblewrap/Docker 沙箱执行，含环境白名单与权限上限

## 适用场景

- 团队自托管一套多用户 Agent 工作环境并集中管理模型密钥
- 为团队成员统一分发技能与 MCP 服务器配置
- 搭建带引用来源的团队知识库问答
- 按人头管控 token 用量与配额

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: **Enterprise agents built for teamwork. Multi-user & Multi-agent.**
> L62: - Admins configure OpenAI-compatible model providers once — API keys stay on the server, and members use the models
> L57: - Ships with three agents: pi (Pi SDK), codex and opencode (CLI). The `AgentGateway` and `AgentAdapter` contract ma

## 星数曲线

```mermaid
xychart-beta
    title "oteam-ai/oteam 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 36
    line [29, 31, 32, 33, 34, 35, 35]
```

2026-12-16 29 → 2027-01-02 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1ab9e75cb362` · [字段定义](../../DATASET.md)*
