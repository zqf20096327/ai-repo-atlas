# panelalpha/panelalpha-engine

⭐ 52 · PHP · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/panelalpha/panelalpha-engine) · [官网](https://engine.panelalpha.com/) · 组织维护

**在自有 VPS 上自托管项目，让 AI agent 代管部署与运维**

安装到 VPS 上的自托管引擎：通过 MCP 提供 368 个工具，让用户已有的 AI 助手（Claude Code、Cursor 等）执行部署、域名/SSL 配置、备份恢复、监控、防火墙与 Docker 容器隔离等服务器管理操作。要求 Debian 12/13 或 Ubuntu 22.04/24.04/26.04、至少 2 GB RAM 与 root SSH 登录；提供一行安装脚本与 `pae connect` 连接命令。AI 不直接获得 root，而是经引擎在设定规则内操作；安装后默认开启匿名遥测，可用 `pae telemetry:disable` 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 368 个 MCP 工具，兼容任何支持 MCP 的助手
- 一行安装脚本可同时安装引擎并部署指定 Git 仓库
- 项目级 Docker 隔离，独立限制磁盘/内存/CPU 与端口
- AI 不获得 root，权限可通过只读令牌与工具裁剪控制

## 适用场景

- 把 vibe-coded 或开源项目一键部署到自己的 VPS
- 不熟悉 Docker/证书/备份的用户自托管网站与应用
- 让 AI 助手代为读日志、修部署失败并重新发布
- 在单台服务器上隔离托管多个项目并统一管理域名与备份

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: 368 MCP tools
> L38: PanelAlpha Engine is software you install on your VPS to host AI-built and vibe-coded projects, websites and open s
> L118: Using something else? Any assistant that speaks MCP will work: connecting other assistants.

## 星数曲线

```mermaid
xychart-beta
    title "panelalpha/panelalpha-engine 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 52
    line [38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 51]
```

2026-12-04 38 → 2027-01-02 51（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `987e1c25a53b` · [字段定义](../../DATASET.md)*
