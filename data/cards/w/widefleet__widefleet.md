# widefleet/widefleet

⭐ 111 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/widefleet/widefleet) · [官网](https://widefleet.com/) · 组织维护

**托管 AI 生成内部工具的开源平台：登录、权限、数据库、日志**

面向团队内部应用的开源部署平台：AI（ChatGPT、Claude、Copilot 或编码 agent）负责写工具，应用通过 CLI 部署到 Widefleet，每个应用自动获得公司 SSO 登录、访问组、独立数据库与文件存储、日志和回滚。本地试用走 Docker Compose（Linux x86-64），自托管支持 Docker Compose 与 Kubernetes，可接入自有 PostgreSQL 和对象存储。MIT 许可，全部功能含 SSO 均开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 接入 ChatGPT/Claude/Copilot，或用 SvelteKit/TanStack Start 模板配合编码 agent
- 每个应用自带公司 SSO、访问组、独立数据库与文件存储
- durable Workflows 支持定时、重试与等待事件
- CLI 支持部署、预览、回滚与日志查询

## 适用场景

- 让编码 agent 写内部工具并一键部署给同事使用
- 为公司内部应用统一配置 SSO 与访问权限
- 自托管一套内部应用目录与运行时

## 场景标签

 · 领域:开发者工具/内部应用平台

## 证据(README 行号)

> L5: **Open-source platform for internal tools your team builds with ChatGPT, Claude, Copilot or a coding agent.**
> L7: The AI writes the tool and deploys it to Widefleet. Every tool gets company sign-in, access groups, its own database

## 星数曲线

```mermaid
xychart-beta
    title "widefleet/widefleet 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-30"]
    y-axis "stars" 101 --> 112
    line [102, 104, 106, 109, 111]
```

2026-12-09 102 → 2026-12-30 111（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dbae20f90122` · [字段定义](../../DATASET.md)*
