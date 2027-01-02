# widefleet/widefleet

⭐ 114 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/widefleet/widefleet) · [官网](https://widefleet.com/) · 组织维护

**给团队用 AI 构建的内部工具提供部署、登录、权限、数据与日志的平台**

开源的内部应用平台与 MCP 网关：AI 编码工具（ChatGPT、Claude、Copilot 或编码 agent）编写应用后经 CLI 部署到 Widefleet，每个应用自动获得公司 SSO 登录、访问组、独立数据库与文件存储、日志与回滚。本地以 Docker Compose 运行，生产可自托管于单机 Compose 或 Kubernetes，可接入自有 PostgreSQL 与对象存储；MIT 许可且包含全部功能（含 SSO）。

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

- 通过 MCP 接入 ChatGPT/Claude/Microsoft 365 Copilot 作为构建工具
- 每个应用独立 Worker 与独立数据库、文件存储、键值绑定
- 公司 SSO、访问组管理与共享应用目录
- CLI 支持预览发布、部署历史、回滚与应用日志查询

## 适用场景

- 让团队用 AI 编码工具搭建内部工具并统一部署管理
- 为内部应用配置公司 SSO 登录与访问组权限
- 在一个自托管平台上集中管理内部应用的日志与回滚

## 场景标签

 · 领域:开发者工具/内部应用平台

## 证据(README 行号)

> L5: **Open-source platform for internal tools your team builds with ChatGPT, Claude, Copilot or a coding agent.**
> L7: The AI writes the tool and deploys it to Widefleet. Every tool gets company sign-in, access groups, its own database
> L19: - **Build with your own tools.** Connect ChatGPT, Claude or Microsoft 365 Copilot through MCP, or start with Svelte

## 星数曲线

```mermaid
xychart-beta
    title "widefleet/widefleet 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 101 --> 114
    line [102, 104, 106, 109, 111, 112, 113, 113]
```

2026-12-09 102 → 2027-01-02 113（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c9c23c7762b1` · [字段定义](../../DATASET.md)*
