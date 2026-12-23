# yile2020/fastapi-react-admin

⭐ 247 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.wubunan.com) · 个人维护 · 中文 README

**给开发者的 FastAPI+React 管理后台底座，含权限、审批与 MCP 接入**

pnpm+turbo 单仓管理后端（FastAPI+Celery）、Web 管理台、Electron 桌面模板与 Expo 移动模板，一个 pnpm dev 同时启动前后端。内置 RBAC 与行级数据权限、飞书式审批流设计器、S3 兼容文件存储、开放 API 与通知路由。AI 相关机制：能力经 MCP 以委派 JWT 按登录用户权限暴露给外部 agent 中心，写操作需 Web 端确认；审批流支持 AI 预审与表单填写，可接任意 OpenAI 兼容 API；目录级 CLAUDE.md/AGENTS.md 规则文件供编码助手读取。要求 Node ≥ 22.13、Python ≥ 3.11、uv 与 Docker。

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

- 行级数据权限：同一张表按部门等规则限制可见行
- 外部 agent 经 MCP 以短时委派 JWT 调用工具，写操作需 Web 确认并留审计
- PostgreSQL / SQL Server / MySQL 三库同码切换
- web、桌面（Electron）、移动（Expo）共用一个单仓与类型契约

## 适用场景

- 新建管理系统时直接在底座上写业务逻辑
- 让外部 AI agent 在登录用户权限范围内查询和操作后台数据
- 搭建带审批流的内部业务系统
- 需要桌面端（静默打印、本地硬件）或移动端审批的管理场景

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L64: - **A backend inside the AI ecosystem** — Python + FastAPI; capabilities are exposed over MCP to an external agent 
> L71: - **MCP access that can't overreach** — an external agent hub (Yuxi, LibreChat, Claude Desktop…) calls tools as the
> L100: |**MCP access**|expose capabilities to an external agent hub over MCP · delegation JWT acting as the signed-in use

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 235 --> 268
    line [237, 257, 262, 263, 264, 263, 265, 266, 252, 253, 255, 245, 246, 247, 247]
```

2026-11-24 237 → 2026-12-23 247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d5fbad9d0277` · [字段定义](../../DATASET.md)*
