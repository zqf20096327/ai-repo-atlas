# widefleet/widefleet

⭐ 106 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/widefleet/widefleet) · [官网](https://widefleet.com) · 组织维护

**自托管平台：托管 AI 生成并部署的内部工具应用**

自托管的内部应用托管平台：团队用 ChatGPT、Claude、Copilot 或编程代理编写应用后，通过 CLI 部署到 Widefleet；每个应用获得公司 SSO 登录、访问组、独立数据库与文件存储、日志和回滚能力。支持通过 MCP 接入外部 AI 工具，提供 SvelteKit/TanStack Start 脚手架、队列与工作流后台任务、共享目录发现等机制。MIT 许可，参照部署为单台 Linux x86-64 Docker 主机。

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

- 通过 MCP 连接 ChatGPT、Claude 或 Microsoft 365 Copilot 编写并部署应用
- 每个应用自带公司 SSO、访问组、数据库与文件存储、日志和回滚
- 提供 Queues 与 durable Workflows（计划、重试、等待事件）
- CLI 支持本地开发、隔离预览、部署历史检查与回滚

## 适用场景

- 让 AI 编程工具生成内部工具并统一托管给同事使用
- 企业内部应用统一接入 SSO 与访问组管理
- 自托管运行带数据库和文件存储的内部应用

## 场景标签

 · 领域:开发者工具/内部应用平台

## 证据(README 行号)

> L5: **Open-source platform for internal tools your team builds with ChatGPT, Claude, Copilot or a coding agent.**
> L7: The AI writes the tool and deploys it to Widefleet. Every tool gets company sign-in, access groups, its own database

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `409e93b69662` · [字段定义](../../DATASET.md)*
