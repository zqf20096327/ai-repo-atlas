# epam/ai-dial-chat

⭐ 500 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/epam/ai-dial-chat) · [官网](https://chat.dialx.ai) · 组织维护

**AI DIAL 平台的默认聊天应用 UI（React+NestJS）**

基于 Nx monorepo 的全栈聊天应用：React 19 前端与 NestJS 后端，通过 chat-api 层对接 EPAM AI DIAL Core，承担认证、配置与上游调用。界面由 libs/ 下的包（composer、消息列表、目录、侧边栏等）组合而成，可经 props 重排或替换；支持 iframe 嵌入（overlay）与独立主题主机，模板内置九种身份提供方配置。Node.js 24+/npm 11+ 为运行前提，含 Swagger 文档与 OpenAPI 客户端生成流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 由 libs/ 下可组合包构成界面，通过 props 定制或替换组件
- chat-api 作为 backend-for-frontend 统一处理认证与上游调用
- iframe overlay 嵌入协议，附 Chat Overlay Sandbox 演练页
- 模板内置九种身份提供方（Auth0、Azure AD、Keycloak 等）

## 适用场景

- 为 AI DIAL 部署提供面向用户的聊天界面
- 将聊天窗口以 iframe 嵌入自有宿主页面
- 基于 libs/ 中的包定制专属聊天界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A modern full-stack chat application built with Nx monorepo, featuring a React frontend and NestJS backend with DIAL
> L35: AI DIAL Chat is a comprehensive chat application platform featuring:
> L40: - **Integration**: EPAM AI DIAL Core connectivity

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-chat 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 498 --> 503
    line [501, 502, 501, 500, 499, 500]
```

2026-11-13 501 → 2026-12-12 500（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d14ba2cf4bc7` · [字段定义](../../DATASET.md)*
