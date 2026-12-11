# iflabx/agentifui

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/iflabx/agentifui) · [官网](https://www.agentifui.com) · 组织维护

**面向企业的 Dify/LangChain 应用统一 Web UI**

AgentifUI 是一个面向企业场景的开源 Agent 前端 UI，服务于已有的 Dify 应用与兼容的 LangChain Agent 服务，自身不构建或托管 Agent。单仓库采用 Next.js 16 + React 19 + Fastify 拆分运行时，依赖 PostgreSQL、Redis、MinIO/S3 存储，使用 better-auth 提供登录、SSO 与手机 OTP。支持多应用聊天、chatflow、workflow 与文本生成流，社区版为 Apache 2.0，另有商业许可与支持。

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

- 多应用 UI 覆盖 chat、agent、chatbot、chatflow、workflow 与文本生成流
- Dify 与兼容 LangChain 后端共享聊天/历史，AG-UI 有明确边界支持
- LangChain 原生人工确认（approve/reject）可选启用
- 支持 Docker Compose 或主机/PM2 自托管部署

## 适用场景

- 企业内为多个 Dify 应用提供统一的聊天入口
- 为 LangChain Agent 服务部署自带登录与 SSO 的前端
- 自托管部署带持久化与对象存储的 Agent 交互界面

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: AgentifUI is an enterprise-oriented Agent UI for existing Dify applications and compatible LangChain Agent services,
> L14: ## Key Capabilities

## 星数曲线

```mermaid
xychart-beta
    title "iflabx/agentifui 星数(近 2 点)"
    x-axis ["2026-11-15", "2026-12-11"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-15 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `b4cf50fce242` · [字段定义](../../DATASET.md)*
