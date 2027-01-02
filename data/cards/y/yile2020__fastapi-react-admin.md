# yile2020/fastapi-react-admin

⭐ 248 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yile2020/fastapi-react-admin) · [官网](https://fra.qihanglabs.com) · 组织维护 · 中文 README

**给开发者的 FastAPI+React 管理后台基座，含权限、审批与 AI 助手**

以 pnpm + turbo monorepo 组织的后台基座：后端 FastAPI + Celery，前端 React 19 + shadcn/ui（Base UI），同一仓库含 web 控制台、Electron 桌面模板与 Expo 移动模板。核心机制包括行级数据权限、Feishu 风格审批流设计器、经 MCP 暴露能力给外部 agent hub（委托 JWT 限定为登录用户权限、写操作需 web 确认）、支持 PostgreSQL/SQL Server/MySQL 三库切换。CI 运行 1,600+ 真实数据库与浏览器测试；要求 Node ≥ 22.13、Python ≥ 3.11、uv 和 Docker。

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

- 行级数据权限：角色决定用户表可见行，规则配置错误时 UI 提示
- MCP 访问：外部 agent hub 以登录用户身份经委托 JWT 调用工具，写操作 preview + web 确认 + 审计
- 审批工作流：表单设计器、流程树、或签/加签/退回/超时，支持 AI 预审与 AI 填单
- 1,600+ 针对真实数据库与真实浏览器的测试，50+ 面向 AI 的 CLAUDE.md/AGENTS.md 目录规则文件

## 适用场景

- 新业务系统开发时复用登录、权限、组织结构等基础模块
- 需要 MCP 安全暴露后台能力给 Claude Desktop 等外部 agent
- 需要行级数据权限与审批流的企业管理系统
- 一套代码同时产出 web、桌面与移动端管理界面

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L64: - **A backend inside the AI ecosystem** — Python + FastAPI; capabilities are exposed over MCP to an external agent 
> L71: - **MCP access that can't overreach** — an external agent hub (Yuxi, LibreChat, Claude Desktop…) calls tools as the
> L99: |**Approval workflow**|form designer · flow tree (approve / CC / conditional branches) · approve / reject / transfe

## 星数曲线

```mermaid
xychart-beta
    title "yile2020/fastapi-react-admin 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 243 --> 268
    line [264, 263, 265, 266, 252, 253, 255, 245, 246, 247, 246, 248, 248]
```

2026-12-03 264 → 2027-01-02 248（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c1dc1ae1d016` · [字段定义](../../DATASET.md)*
