# Dingent/Dingent

⭐ 54 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Dingent/Dingent) · [官网](https://ngdc.cncb.ac.cn/dingent/) · 组织维护

**面向开发者的一体化 AI Agent 应用开发框架**

跨平台 AI Agent 框架，将 Python 后端、Next.js 前端、基于工作区的协作、助手/工作流管理、插件执行与聊天运行时 API 集成为单个可部署应用。后端为 FastAPI 服务，持久层用 SQLModel 加 Alembic 迁移，内置邮箱密码认证、JWT 令牌与工作区角色权限，并提供 CAS 及企业私有 SSO 的扩展点。README 主要覆盖开发、认证与构建流程，项目处于活跃开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI 后端 + Next.js 前端 + 聊天运行时 API 打包为一个可部署应用
- 助手、工作流、插件、市场、日志与模型配置服务
- 两层认证模型：外部身份认证 + Dingent JWT 与工作区权限
- 开放 SSO 扩展点（CAS 与企业私有 Provider）

## 适用场景

- 搭建带助手与工作流管理的 Agent 应用
- 企业内部部署并接入自有 SSO 身份认证
- 按工作区协作管理与运行 Agent 插件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Dingent is a cross-platform AI agent framework. It combines a Python backend, a Next.js frontend, workspace-based co
> L9: The project is under active development. The current codebase is centered around the bundled FastAPI service and the

## 星数曲线

```mermaid
xychart-beta
    title "Dingent/Dingent 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-28", "2026-12-06"]
    y-axis "stars" 50 --> 55
    line [51, 52, 54, 54]
```

2026-11-06 51 → 2026-12-06 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a102b0e1fb6a` · [字段定义](../../DATASET.md)*
