# widefleet/widefleet

⭐ 106 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/widefleet/widefleet) · [官网](https://widefleet.com) · 个人维护

**供团队用 AI 构建并部署内部工具的开源平台**

开源内部工具平台：用户用 ChatGPT、Claude、Copilot 等通过 MCP 编写应用，部署到 Widefleet 后自动获得公司 SSO 登录、访问组权限、独立数据库与文件存储、日志和回滚能力。每个应用和预览运行在独立 Worker 中；支持通过 Compose 在单台 Linux 服务器自托管，或用 Kubernetes 分担应用流量，可接入自有 PostgreSQL 和对象存储。全部功能（含 SSO）以 MIT 许可提供。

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

- 通过 MCP 接入 ChatGPT/Claude/Copilot，或默认 SvelteKit、TanStack Start 模板由编码代理开发
- 每个应用自动获得公司 SSO、访问组、独立数据库、文件存储、日志与回滚
- CLI 完成 init/login/preview/deploy 的构建与部署流程
- 支持 Docker Compose 与 Kubernetes 自托管，可接自有 PostgreSQL 与对象存储

## 适用场景

- 团队成员用 AI 编写内部工具并统一部署管理
- 为企业内部应用配置 SSO 登录与访问组权限
- 在自托管服务器上运行带独立数据库与存储的内部应用

## 场景标签

 · 领域:开发者工具/内部工具部署平台

## 证据(README 行号)

> L5: **Open-source platform for internal tools your team builds with ChatGPT, Claude, Copilot or a coding agent.**
> L7: The AI writes the tool and deploys it to Widefleet. Every tool gets company sign-in, access groups, its own database
> L17: - **Build with your own tools.** Connect ChatGPT, Claude or Microsoft 365 Copilot through MCP, or start with Svelte

## 星数曲线

```mermaid
xychart-beta
    title "widefleet/widefleet 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 101 --> 107
    line [102, 104, 106, 106]
```

2026-12-09 102 → 2026-12-18 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `e88bee71f4b1` · [字段定义](../../DATASET.md)*
