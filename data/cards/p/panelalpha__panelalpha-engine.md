# panelalpha/panelalpha-engine

⭐ 38 · PHP · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/panelalpha/panelalpha-engine) · [官网](https://engine.panelalpha.com/) · 组织维护

**给自托管用户的 AI 代理服务器管理面板：代理部署运维多项目**

安装在 VPS 上的自托管软件，用于托管 AI 生成的项目、网站与开源应用。通过 MCP 向 Claude Code、Cursor 等代理暴露 325 个工具，代理经由引擎（而非直接 root）完成部署、维护与服务器管理。内置项目级 Docker 容器隔离、staging/live 环境、备份恢复、Let's Encrypt 证书、防火墙/WAF、Cloudflare 集成与监控。要求 Debian 12/13 或 Ubuntu 22.04/24.04/26.04、至少 2 GB 内存。默认开启匿名遥测，可用命令关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供 325 个工具供 AI 代理调用，代理不获得 root 权限
- 项目级 Docker 容器隔离，独立的磁盘/内存/CPU 限制
- staging/live 双环境与双向推送、自动备份与恢复
- 一行 curl 脚本安装，支持多语言文档

## 适用场景

- 在 VPS 上用自然语言让 AI 代理部署和维护多个项目
- 不想手管 Docker/证书/备份的非运维用户自托管
- 给每个项目做隔离并限制代理可执行的操作范围

## 场景标签

 · 领域:开发运维/自托管工具

## 证据(README 行号)

> L38: PanelAlpha Engine is software you install on your VPS to host AI-built and vibe-coded projects, websites and open s
> L49: - Project isolation with separate Docker containers
> L118: Using something else? Any assistant that speaks MCP will work: connecting other assistants.

## 星数曲线

```mermaid
xychart-beta
    title "panelalpha/panelalpha-engine 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-16", "2026-12-07"]
    y-axis "stars" 33 --> 39
    line [34, 36, 37, 38, 38]
```

2026-11-07 34 → 2026-12-07 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `514b9fa96e16` · [字段定义](../../DATASET.md)*
