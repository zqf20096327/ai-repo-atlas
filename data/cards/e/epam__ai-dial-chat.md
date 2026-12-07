# epam/ai-dial-chat

⭐ 500 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/epam/ai-dial-chat) · [官网](https://chat.dialx.ai) · 组织维护

**AI DIAL 的默认聊天 UI：React+NestJS 全栈聊天应用**

EPAM AI DIAL 的默认聊天前端，Nx monorepo 组织：React 前端与 NestJS 后端（BFF），通过 DIAL Core 对接上游模型服务。界面由 libs/ 下多个包组合（composer、消息列表、目录、侧边栏等），通过 props 注入数据与行为，便于重排或替换而不必 fork 整个应用。支持以 iframe 嵌入宿主页面的 Overlay 模式（postMessage 协议）、CSS 自定义属性主题、多语言与 RTL、多种身份提供方。旧版 0.x 分支维护至 2026 年底，无原地升级路径。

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

- React 前端 + NestJS BFF，经 chat-api 统一处理认证、配置与上游调用
- UI 由 libs/ 下多个库组合，可按 props 定制或替换
- 支持 iframe 嵌入（postMessage 协议）与九种身份提供方
- 多语言就绪，RTL 支持，主题以 CSS custom properties 提供

## 适用场景

- 为 AI DIAL 平台部署一套默认聊天界面
- 将聊天窗口以 iframe 嵌入自己的宿主页面
- 基于 libs/ 中的库重新组合出定制聊天前端

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A modern full-stack chat application built with Nx monorepo, featuring a React frontend and NestJS backend with DIAL
> L17: - **A backend-for-frontend.** The frontend no longer talks to DIAL Core
> L40: - **Integration**: EPAM AI DIAL Core connectivity

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-chat 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-26", "2026-12-04", "2026-12-07"]
    y-axis "stars" 499 --> 503
    line [502, 501, 502, 501, 500, 500]
```

2026-11-07 502 → 2026-12-07 500（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e628de602dae` · [字段定义](../../DATASET.md)*
