# widefleet/widefleet

⭐ 113 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/widefleet/widefleet) · [官网](https://widefleet.com/) · 组织维护

**供团队用 AI 生成内部应用并托管的开源 MCP 网关平台**

开源的内部工具平台与 MCP 网关：AI（ChatGPT/Claude/Copilot 或编码 agent）编写应用后经 CLI 部署到平台，每个应用获得公司 SSO 登录、访问分组、独立数据库与文件存储、日志与回滚。本地以 Docker Compose 运行（Linux x86-64），支持自托管于单台服务器或 Kubernetes，可接入自有 PostgreSQL 与对象存储。MIT 许可，功能全量包含。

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

- 通过 MCP 接入 ChatGPT/Claude/Microsoft 365 Copilot 等 AI 构建工具
- 每个应用具备 SSO、访问组、独立数据库、文件存储、日志与回滚
- CLI 完成 init/login/deploy/preview/logs 全流程
- 支持 Docker Compose 单机与 Kubernetes 多节点自托管

## 适用场景

- 为团队搭建带统一登录和权限管理的内部工具
- 让 AI 编写应用后直接部署到公司内部目录供同事使用
- 自托管一个带数据库与存储绑定的应用运行时

## 场景标签

 · 领域:开发者工具/内部应用平台

## 证据(README 行号)

> L5: **Open-source platform for internal tools your team builds with ChatGPT, Claude, Copilot or a coding agent.**
> L7: The AI writes the tool and deploys it to Widefleet. Every tool gets company sign-in, access groups, its own database
> L19: - **Build with your own tools.** Connect ChatGPT, Claude or Microsoft 365 Copilot through MCP, or start with Svelte

## 星数曲线

```mermaid
xychart-beta
    title "widefleet/widefleet 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 101 --> 114
    line [102, 104, 106, 109, 111, 112, 113]
```

2026-12-09 102 → 2027-01-01 113（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `40271f06e098` · [字段定义](../../DATASET.md)*
