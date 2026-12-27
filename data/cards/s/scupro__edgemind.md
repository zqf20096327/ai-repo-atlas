# scupro/edgemind

⭐ 12 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/scupro/edgemind) · 个人维护 · 中文 README

**自托管单用户 serverless AI agent 工作台：聊天/RAG/记忆/技能一体化**

面向个人自托管部署的 AI agent Web 应用，功能覆盖流式对话、项目与知识库（浏览器端解析分块 + pgvector 混合检索）、三层记忆、Agent Skills（兼容 SKILL.md 格式）、远程 MCP、代码执行、定时任务与用量仪表盘。模型与搜索提供商在 UI 内配置，API 密钥加密存于自有数据库。主打 Netlify Functions 部署，也可部署到 Cloudflare Pages、Vercel 或以 Node/Docker 长驻运行，数据存于 Neon Postgres 与 S3 兼容对象存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 循环支持并行工具调用、五级权限模式与全程审计日志
- 知识库 RAG：浏览器端解析分块，pgvector + 全文检索 RRF 融合
- 兼容 Agent Skills 格式与远程 MCP（含 OAuth 2.1 认证）
- Console 多智能体：任务委派、群聊协作与 A2A 协议互通

## 适用场景

- 在自有 serverless 平台上部署一个私人 ChatGPT 式工作台
- 为个人项目搭建带引用的知识库问答与长期记忆
- 通过 Console 管理多个 agent 并按计划自动执行任务

## 场景标签

`Agent 记忆` `多智能体` `文档问答` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: EdgeMind is a **single-user, self-hosted, serverless** AI agent workspace that feels like Claude or ChatGPT: chat, p
> L37: - Agent loop: parallel tool calls, a step cap, every step persisted to the database (survives disconnects; a pendin

## 星数曲线

```mermaid
xychart-beta
    title "scupro/edgemind 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-20 11 → 2026-12-27 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1c5d9148c902` · [字段定义](../../DATASET.md)*
