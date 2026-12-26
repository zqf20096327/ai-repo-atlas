# epam/ai-dial-chat

⭐ 500 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/epam/ai-dial-chat) · [官网](https://chat.dialx.ai) · 组织维护

**给企业开发者的 AI DIAL 平台全栈聊天界面**

EPAM AI DIAL 的默认聊天 UI，React 19 前端 + NestJS 后端，通过 BFF 层（chat-api）统一处理认证、配置与对 DIAL Core 的上游调用。界面由 libs/ 下的包（消息列表、目录、侧边栏、面板等）组合而成，可通过 props 换肤与重排；支持 iframe 嵌入（overlay，postMessage 协议）、主题 CSS 变量定制、九种身份提供方、多语言与 RTL。1.0 为重写版本，无原地升级路径，旧版在 development-0.x 分支维护至 2026 年底。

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

- 由 libs/ 包组合的界面，可按 props 换肤/重排/替换组件
- BFF 架构：认证、配置与 DIAL Core 调用集中在 chat-api
- iframe overlay 嵌入协议，附 Chat Overlay Sandbox 演练页
- 模板内置九种身份提供方（Auth0、Azure AD、Keycloak、Okta 等）

## 适用场景

- 为 AI DIAL 平台部署统一的聊天入口界面
- 把聊天窗口以 iframe 方式嵌入自有宿主页面
- 基于 libs/ 包定制企业专属的聊天前端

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
    x-axis ["2026-11-27", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 498 --> 502
    line [501, 500, 499, 500, 499, 500, 500]
```

2026-11-27 501 → 2026-12-26 500（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b36fc5c079b0` · [字段定义](../../DATASET.md)*
