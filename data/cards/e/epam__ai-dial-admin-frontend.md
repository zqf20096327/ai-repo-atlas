# epam/ai-dial-admin-frontend

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/epam/ai-dial-admin-frontend) · [官网](https://dialx.ai) · 组织维护

**AI DIAL 管理后台的 Web 前端，供管理员管理 DIAL 平台**

基于 Next.js（React 服务端渲染框架）构建的 Web 应用，作为 AI DIAL Admin Panel 的用户界面，通过 NX 管理项目结构。需要配置 DIAL_ADMIN_API_URL 与 DIAL_CORE_API_URL 等环境变量连接后端，支持 Auth0、Azure AD、GitLab、Google 等身份提供方集成，并提供主题配置、菜单隐藏、Grafana 链接、MCP Registry 与部署管理等可选开关。README 仅覆盖开发者环境搭建、构建、测试流程；功能详情需参阅 User Guide。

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

- 基于 Next.js + NX 的管理后台前端，git clone 源码部署
- 支持 Auth0、Azure AD、GitLab、Google 等身份提供方配置
- 提供大量环境变量开关：主题、菜单、Grafana 链路、MCP Registry、部署管理器等
- 提供生产模式构建（npm run build）与单元测试命令

## 适用场景

- 为 AI DIAL 平台部署管理后台界面
- 配置管理员角色的身份认证与登录提供方
- 通过环境变量定制管理界面的菜单与主题

## 场景标签

 · 领域:LLM 基础设施/平台管理

## 证据(README 行号)

> L5: This project is a web application built using Next.js, a React framework with server-rendering capabilities. It can 
> L81: |`DIAL_ADMIN_API_URL`|Yes|AI DIAL Admin Backend API url. Refer to AI DIAL Admin Backend.|Any string||

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-admin-frontend 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-24", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bab188886c63` · [字段定义](../../DATASET.md)*
