# iblai/os

⭐ 585 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/iblai/os) · [官网](https://ibl.ai/join) · 组织维护

**面向组织的多平台 AI agent 构建与部署前端**

ibl.ai 平台的开源前端，用于构建、部署和管理对话式 AI agent：可配置 LLM、系统提示词、工具与安全过滤，支持 RAG 训练（文档上传、云盘接入、网站爬取）、网页搜索、深度研究、LiveKit WebRTC 实时语音通话、屏幕共享、分析与多租户/SSO/RBAC/计费/白标。基于 React 19、Redux Toolkit、Radix UI 与 Tailwind CSS，一套代码发布为 Web、Chrome 扩展、macOS/Windows/Linux/iOS/Android 客户端（原生应用为 webview 外壳）。需 ibl.ai 后端平台提供认证、agent API 与数据服务，后端不在本仓库内；企业完整后端需联系获取许可。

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

- 一套代码发布 Web/macOS/Windows/Linux/iOS/Android/Chrome 多端
- RAG 训练：文档上传、Google Drive/OneDrive/Dropbox 接入、网站爬取
- LiveKit WebRTC 实时语音通话与屏幕共享
- 多租户、SSO（OAuth/OIDC/SAML）、RBAC、Stripe 计费、白标

## 适用场景

- 为组织搭建可配置的对话式 AI agent 平台
- 上传文档或接入云盘为 agent 做知识训练
- 将 agent 通过 iframe 嵌入自有站点并按 API key 集成

## 场景标签

`聊天机器人` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L59: - **AI Agents** — configurable LLMs, system prompts, tools, and safety filters
> L66: - **RAG Training** — upload docs, connect Google Drive / OneDrive / Dropbox, or crawl sites
> L170: > **Note**: ibl.ai/os requires the ibl.ai backend platform for authentication, AI agent APIs, and data services. T

## 星数曲线

```mermaid
xychart-beta
    title "iblai/os 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 580 --> 644
    line [639, 600, 592, 591, 590, 589, 591, 592, 591, 589, 587, 586, 585, 585]
```

2026-11-17 639 → 2026-12-16 585（-54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3e371e0ce71a` · [字段定义](../../DATASET.md)*
