# epam/ai-dial-chat

⭐ 500 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/epam/ai-dial-chat) · [官网](https://chat.dialx.ai) · 组织维护

**AI DIAL 平台的默认全栈聊天界面**

AI DIAL Chat 是 EPAM AI DIAL 平台的聊天应用，前端为 React 19 + TypeScript + Vite，后端为 NestJS REST API，前端不直接访问 DIAL Core，而由 chat-api 承担认证、配置与上游调用。界面由 libs/ 下的库组合而成，可通过 props 定制样式与行为；支持 iframe 嵌入（chat-overlay）、多语言与 RTL、九种身份提供方配置。旧版 0.x 分支维护至 2026 年底，1.0 为重写，无原地升级路径。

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

- React + NestJS 全栈架构，chat-api 作为 backend-for-frontend 承担认证与上游调用
- 界面拆分为 libs/ 下的可复用库，通过 props 定制与替换
- chat-overlay 支持以 iframe + postMessage 协议嵌入宿主页面
- 模板内置 Auth0、Azure AD、Keycloak、Okta 等九种身份提供方配置

## 适用场景

- 为 AI DIAL 平台部署一套聊天前端与后端 API
- 将聊天界面以 iframe 形式嵌入企业自有页面
- 基于 libs/ 中的界面库定制自己的聊天应用

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A modern full-stack chat application built with Nx monorepo, featuring a React frontend and NestJS backend with DIAL
> L17: - **A backend-for-frontend.** The frontend no longer talks to DIAL Core
> L40: - **Integration**: EPAM AI DIAL Core connectivity

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-chat 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 498 --> 503
    line [501, 502, 501, 500, 499, 500, 500]
```

2026-11-17 501 → 2026-12-16 500（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `1041b2e99c46` · [字段定义](../../DATASET.md)*
