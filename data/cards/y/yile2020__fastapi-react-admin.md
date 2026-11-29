# yile2020/fastapi-react-admin

⭐ 262 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.wubunan.com) · 个人维护 · 中文 README

**AI 协作开发的管理后台基础工程：权限/审批/AI助手开箱即用**

FastAPI + React 19 + shadcn/ui 的 monorepo 管理后台基座，后端与 web 管理端、Electron 桌面模板、Expo 移动端模板同仓。内置行级数据权限、飞书式审批流设计器、权限绑定的 AI 助手（写入需预览确认并留审计，工具经 MCP 网关暴露）、S3 分片续传文件、OpenAPI 类型契约。CI 运行 1,600+ 无 mock 的真实数据库与浏览器测试，50+ 目录级 CLAUDE.md/AGENTS.md 规则文件供编码助手读取。需 Node ≥22.13、Python ≥3.11、uv 与 Docker。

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

- 行级数据权限：角色决定同一表中可见的行
- AI 助手权限与数据范围绑定，写入操作预览确认并审计，附 MCP 网关
- React 19 <Activity> 多标签保活，URL 承载视图状态
- 1,400+ 后端 pytest + 150+ Playwright E2E，对真实数据库与浏览器、无 mock

## 适用场景

- 新管理系统直接在基座上写业务逻辑，跳过登录/权限/审批等首周工作
- 需要部门级数据隔离的后台（如部门经理只看本部门用户）
- AI 编码助手参与开发、需要契约检查与架构约束护航的团队
- 一套代码同时产出 web、桌面与移动端客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **A batteries-included admin foundation · FastAPI + React 19 + shadcn/ui**
> L64: - **A backend inside the AI ecosystem** — Python + FastAPI, with the built-in AI assistant on pydantic-ai
> L71: - **An AI assistant that can't overreach** — it can do exactly what the signed-in user can do; write actions are pr

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 234 --> 264
    line [236, 237, 257, 262, 262]
```

2026-11-20 236 → 2026-11-29 262（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4f1a8bda6cd7` · [字段定义](../../DATASET.md)*
