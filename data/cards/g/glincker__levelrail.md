# glincker/levelrail

⭐ 427 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/glincker/levelrail) · [官网](https://levelrail.com) · 组织维护 · 中文 README

**自托管 PaaS：git push 部署应用、数据库、AI 工具与 DNS 到自己服务器**

由 GLINR Studios 开发的开源（Apache 2.0）自托管 PaaS，单个 Go 二进制加 SQLite 构成控制平面，README 标称空闲内存 223 MB。核心流程为 git push 触发构建（Dockerfile/Compose/Railpack）并上线 HTTPS，支持回滚、金丝雀、每 PR 预览环境。内置 13 种数据库引擎（含备份与恢复演练）、660+ 一键应用目录、通配符证书与防火墙等边缘功能。AI 相关：一键部署 Ollama 与 n8n，提供 259 个 MCP 工具供编码代理在权限控制下部署和调试，安装可通过 Linux 脚本、CLI（Homebrew/npm/Scoop）、Docker 镜像、Terraform/OpenTofu 或 macOS 桌面应用。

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

- git push 部署，支持健康检查、回滚与每 PR 预览环境
- 660+ 一键应用目录（22 类，346 条有实测通过记录）
- 259 个 MCP 工具，供 Claude Code、Cursor 等 MCP 客户端代理操作
- 一键 Ollama/n8n，13 种数据库引擎与备份恢复演练

## 适用场景

- 在自己的服务器上一站式托管应用、数据库和域名
- 用编码代理（MCP 客户端）代为部署和调试代码仓库
- 为每个 PR 自动生成带独立数据库分支的预览环境
- 自托管 Ollama、n8n 等 AI 工具

## 场景标签

 · 领域:开发者工具/PaaS 部署平台

## 证据(README 行号)

> L39:  Levelrail is your own self-hosting platform for apps, databases, AI tools and domains.
> L239: |**AI ready**|259 MCP tools, so coding agents deploy and debug under your permission rules|Terraform OpenTofu MCP|

## 星数曲线

```mermaid
xychart-beta
    title "glincker/levelrail 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 100 --> 456
    line [129, 132, 134, 189, 199, 202, 204, 208, 210, 211, 398, 410, 420, 427]
```

2026-10-31 129 → 2026-12-14 427（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `279b3b3b1f34` · [字段定义](../../DATASET.md)*
