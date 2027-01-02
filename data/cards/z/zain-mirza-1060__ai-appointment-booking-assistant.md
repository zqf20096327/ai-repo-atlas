# zain-mirza-1060/ai-appointment-booking-assistant

⭐ 14 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zain-mirza-1060/ai-appointment-booking-assistant) · 个人维护

**对话式预约聊天机器人：登录后与 AI 聊天完成预约**

三服务微服务架构的预约系统：Next.js 前端提供聊天界面与登录注册，Express 后端负责 JWT 认证、预约 CRUD、限流并将消息转发给 FastAPI 服务；后者用 LangChain 运行结构化预约流程，带会话记忆，信息齐全后回调后端在 PostgreSQL 创建预约。LLM 供应商可通过 LLM_PROVIDER 在 OpenAI 与 Anthropic 间切换。Docker Compose 编排全栈，各服务有独立测试。前端 WebSocket 工具已存在但后端尚无 WebSocket 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangChain 抽象按 LLM_PROVIDER 切换 OpenAI 或 Anthropic
- 引导式预约流程，按会话独立管理对话记忆与状态
- JWT 认证 + bcrypt 哈希 + 限流与请求校验
- Swagger 与 FastAPI 自动文档，Jest/Playwright/pytest 多层测试

## 适用场景

- 替代填表式预约，通过聊天引导用户完成预约
- 以三服务架构为参考搭建 LLM 对话业务系统
- 学习 LangChain 会话记忆与回调创建业务数据的整合方式

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: TeraLeads is a multi-service appointment-booking system. Users sign in through a Next.js frontend and chat with an 
> L20: The Express backend owns authentication, appointments, and rate limiting, and forwards chat messages to a Python Fa

## 星数曲线

```mermaid
xychart-beta
    title "zain-mirza-1060/ai-appointment-booking-assistant 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 13, 14, 14]
```

2026-12-30 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `78b87061fe9c` · [字段定义](../../DATASET.md)*
