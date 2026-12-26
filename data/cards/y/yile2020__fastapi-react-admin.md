# yile2020/fastapi-react-admin

⭐ 246 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.qihanglabs.com) · 组织维护 · 中文 README

**AI 友好的 FastAPI+React 后台管理基座：权限/审批/MCP 一体**

基于 FastAPI + React 19 + shadcn/ui 的单体仓库后台基座，含 web 控制台、Electron 桌面模板与 Expo 移动模板，一条 pnpm dev 同时启动前后端。内置 RBAC 与行级数据权限、飞书式审批流设计器、MCP 代理接入（委托 JWT 以登录用户身份调用工具、写操作需网页确认并审计）、S3 兼容分片续传文件、Open API 与消息通知等模块。面向需要在 AI 辅助编码下快速启动新业务系统的团队；要求 Node ≥22.13、Python ≥3.11、uv 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行级数据权限：同一张表按部门/角色限定可见数据行
- MCP 接入：外部 agent hub 以委托 JWT 按登录用户权限调用工具，写操作预览确认并审计
- pnpm+turbo 单仓库覆盖 web/桌面/移动，OpenAPI 生成前后端契约并在 CI 校验
- 1,600+ 测试对真实数据库与浏览器运行，无 mock

## 适用场景

- 新后台管理系统跳过登录/权限/审批等基建，直接写业务逻辑
- 让外部 AI agent 以用户身份安全调用系统能力
- 团队需要 Electron 桌面端或移动审批端

## 场景标签

 · 领域:企业管理系统/后台基座

## 证据(README 行号)

> L9: Row-level permissions · multi-tab that keeps state · approval workflow · MCP access for AI agents that can't overrea
> L64: - **A backend inside the AI ecosystem** — Python + FastAPI; capabilities are exposed over MCP to an external agent 

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 243 --> 268
    line [262, 263, 264, 263, 265, 266, 252, 253, 255, 245, 246, 247, 246, 246]
```

2026-11-27 262 → 2026-12-26 246（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `11a97bc756fa` · [字段定义](../../DATASET.md)*
