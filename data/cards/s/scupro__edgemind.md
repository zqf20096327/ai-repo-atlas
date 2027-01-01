# scupro/edgemind

⭐ 12 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/scupro/edgemind) · 个人维护 · 中文 README

**单用户自托管 serverless AI agent 工作区网页应用**

EdgeMind 是部署在 Netlify/Cloudflare Pages/Vercel 或 Node/Docker 上的单用户自托管 agent 应用，功能覆盖流式对话、项目空间、文件管理、知识库（RAG）、三层记忆、Skills、远程 MCP、联网搜索、代码执行、定时任务与多 agent 控制台。Agent 循环支持并行工具调用、步骤持久化、五级权限模式与审计日志；规划与四类守卫（先读后写、截断检查、重复失败阻断、变更验证）约束有状态操作。所有模型与搜索 provider 在 UI 中配置，API key 加密存于自有数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 循环含并行工具调用、步骤持久化与断线恢复，前台模式按约 50 秒检查点续跑以适配 serverless 时限
- 规划与守卫机制：todo 计划门控、先读后写、截断守卫、重复失败阻断、变更后验证，五级权限模式与工具调用审计日志
- 知识库在浏览器端解析分块，pgvector 向量 + CJK bigram 全文检索经 RRF 融合，可选 Jina/Cohere/Voyage 重排
- 多 agent 控制台：任务派发与相互委派、群聊 @mention、审批收件箱，支持开放 A2A 协议对接外部 agent

## 适用场景

- 自托管一个不依赖单一厂商的 ChatGPT/Claude 式个人 agent 工作区
- 为个人项目建立带文件、知识库与记忆的项目空间并运行长任务
- 通过控制台调度多个 agent 协作完成任务并集中审批工具调用
- 让模型按 cron 定时执行带审批的自动化任务并跟踪 token 花费

## 场景标签

`多智能体` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: EdgeMind is a **single-user, self-hosted, serverless** AI agent workspace that feels like Claude or ChatGPT: chat, p
> L37: - Agent loop: parallel tool calls, a step cap, every step persisted to the database (survives disconnects; a pendin

## 星数曲线

```mermaid
xychart-beta
    title "scupro/edgemind 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-26", "2027-01-01"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-20 11 → 2027-01-01 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `af66da988ca6` · [字段定义](../../DATASET.md)*
