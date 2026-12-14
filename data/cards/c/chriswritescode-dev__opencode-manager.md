# chriswritescode-dev/opencode-manager

⭐ 1,123 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/chriswritescode-dev/opencode-manager) · [官网](https://opencodemanager.app) · 个人维护

**OpenCode 编码 agent 的自托管 Web 管理面板**

自托管的 OpenCode 命令中心，将编码 agent 会话、git、终端与定时任务集中在一个 Web 应用中，支持桌面与手机（PWA）访问。通过官方安装脚本以 Docker Compose 部署，首次启动创建管理员账户；仓库为 pnpm monorepo，含 backend（Bun+Hono）、frontend（React+Vite）、shared 与 ocm CLI 四部分，开发者可用 pnpm 脚本本地运行。文档、需求与源码安装方式在独立站点提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集中管理 OpenCode 会话、git、终端与定时任务
- 手机与桌面均可访问（PWA）
- 提供一键安装脚本，基于 Docker Compose v2 运行
- 含 `ocm` CLI 与 pnpm workspace 开发结构

## 适用场景

- 在手机上远程查看和操控 OpenCode 编码 agent 会话
- 为团队自托管一个集中管理 agent 会话与 git 的面板
- 在移动端处理 agent 的权限请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A self-hosted command center for OpenCode. Sessions, git, terminal, and schedules in one web app, on your desktop a
> L34: Requires Docker with Compose v2.

## 星数曲线

```mermaid
xychart-beta
    title "chriswritescode-dev/opencode-manager 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1077 --> 1127
    line [1081, 1090, 1094, 1096, 1097, 1099, 1101, 1107, 1108, 1110, 1109, 1111, 1113, 1115, 1117, 1116, 1118, 1120, 1122, 1123, 1123]
```

2026-11-15 1,081 → 2026-12-14 1,123（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `98c1063e4aa5` · [字段定义](../../DATASET.md)*
