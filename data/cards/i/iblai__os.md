# iblai/os

⭐ 583 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/iblai/os) · [官网](https://ibl.ai/join) · 组织维护

**面向组织的多平台 AI Agent 构建与管理平台前端**

ibl.ai/os 是 ibl.ai 平台的开源前端：用于构建、部署和管理对话式 AI Agent，支持可配置 LLM、系统提示词、工具与安全过滤，RAG 训练（文档上传、Google Drive/OneDrive/Dropbox 接入、站点抓取）、MCP 工具服务器扩展、WebRTC 语音通话、多租户、SSO/RBAC、Stripe 计费与 iframe 嵌入。同一代码库发布为 Web、macOS、Windows、Linux、iOS、Android 与 Chrome 扩展。依赖 ibl.ai 后端平台提供认证、Agent API 与数据服务，后端代码不在本仓库内，完整后端需企业许可。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一代码库覆盖 Web/macOS/Windows/Linux/iOS/Android/Chrome 七个端
- Agent 支持可配置 LLM、系统提示词、工具、MCP 服务器与安全过滤
- RAG 训练：文档上传、网盘接入与站点抓取；WebRTC 实时语音通话
- 内置多租户、SSO（OAuth/OIDC/SAML）、RBAC、Stripe 计费与白标

## 适用场景

- 为组织搭建可多端分发的对话式 AI Agent 平台
- 用自有文档和网盘资料做 RAG 训练并上线 Agent
- 企业环境下的多租户 SSO/RBAC 部署与白标交付

## 场景标签

`聊天机器人` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Build, deploy, and manage intelligent conversational agents — from prototype to production, in minutes. One codebase
> L59: - **AI Agents** — configurable LLMs, system prompts, tools, and safety filters
> L170: > **Note**: ibl.ai/os requires the ibl.ai backend platform for authentication, AI agent APIs, and data services. T

## 星数曲线

```mermaid
xychart-beta
    title "iblai/os 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 578 --> 644
    line [639, 600, 592, 591, 590, 589, 591, 592, 591, 589, 587, 586, 585, 584, 583]
```

2026-11-19 639 → 2026-12-18 583（-56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3c216071050e` · [字段定义](../../DATASET.md)*
