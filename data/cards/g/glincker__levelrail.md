# glincker/levelrail

⭐ 442 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/glincker/levelrail) · [官网](https://levelrail.com) · 组织维护

**自托管 PaaS：一台服务器上部署应用、数据库、AI 工具与 DNS**

由 GLINR Studios 开发的开源自托管 PaaS（Apache 2.0，单一 Go 二进制）：git push 部署应用、13 种数据库引擎、660+ 一键应用、自动 HTTPS 与 DNS、备份回滚、预览环境、空闲休眠（闲置 223 MB 内存）。通过 dashboard、CLI、API、Terraform 或 MCP 操作，内置 271 个 MCP 工具供编码代理按权限部署调试。需要 amd64/arm64 Linux 服务器与 systemd，容器运行依赖 Docker 或 Podman（都没有时安装 Docker）。提供在线只读演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git push 部署，支持 Dockerfile/Compose/Railpack 构建、金丝雀发布与一键回滚
- 660+ 一键应用模板（22 类）与 13 种数据库引擎，含 PR 级数据库分支与数据脱敏
- 271 个 MCP 工具供 Claude Code、Cursor 等编码代理在权限范围内部署与调试
- 单一 Go 二进制 + SQLite，空闲 223 MB 内存，休眠应用按请求唤醒

## 适用场景

- 在自家服务器或 VPS 上一站式托管应用与数据库
- 为每个 Pull Request 自动生成预览环境与数据库分支
- 让编码代理通过 MCP 代替人工执行部署和排障
- 从 Coolify、Heroku、Vercel 等平台迁移自托管工作负载

## 场景标签

 · 领域:开发运维/自托管平台

## 证据(README 行号)

> L39:  Levelrail is your own self-hosting platform for apps, databases, AI tools and domains.
> L53:  One-click Ollama and n8n. Claude Code, Cursor and others deploy over MCP.
> L239: |**AI ready**|271 MCP tools, so coding agents deploy and debug under your permission rules|Terraform OpenTofu MCP|

## 星数曲线

```mermaid
xychart-beta
    title "glincker/levelrail 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 98 --> 473
    line [129, 132, 134, 189, 199, 202, 204, 208, 210, 211, 398, 410, 420, 427, 434, 442]
```

2026-10-31 129 → 2026-12-16 442（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a22d24355a8e` · [字段定义](../../DATASET.md)*
