# Nikhil-creat/foldcraft-chat

⭐ 4 · HTML · 推送 2026-11-14 · [GitHub](https://github.com/Nikhil-creat/foldcraft-chat) · [官网](https://foldcraft-chat-backend.vercel.app) · 个人维护

**给开发者提供内置 AI 助手与审核的实时消息平台示例**

实时消息平台演示项目：WebSocket 服务端提供消息排序、去重、限流、PII 清洗与 Redis Pub/Sub；通过 @AI-Agent 提供对话与混合 RAG，CNN 模型做图片审核；前端为 React + Tailwind 站点，含遥测演示与命令面板；附 k6 WebSocket 压力测试脚本与 docker-compose 基础设施配置。API 通过 Vercel serverless 函数调用 Groq，需自行设置 GROQ_API_KEY 与 WS_URL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebSocket 服务端含排序、去重、限流、PII 清洗与 Redis Pub/Sub
- @AI-Agent 提供对话与混合 RAG 能力
- CNN 图片审核与 OpenTelemetry 遥测演示
- 提供 docker-compose 基础设施配置与 k6 压力测试脚本

## 适用场景

- 搭建带 AI 助手与内容审核的实时聊天应用
- 参考其 WebSocket 服务端的限流与去重实现
- 演示 AI 对话与 RAG 集成到消息平台的流程

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Futuristic showcase for a realtime messaging platform: agentic AI, RAG, CNN moderation, WebSockets, Docker.
> L7: - `backend/` — WebSocket server (Redis Pub/Sub, ordering, dedupe, rate limit, PII scrub)

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/foldcraft-chat 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c367694bc247` · [字段定义](../../DATASET.md)*
