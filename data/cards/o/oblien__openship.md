# oblien/openship

⭐ 15,599 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/oblien/openship) · [官网](https://openship.io) · 组织维护

**自托管部署平台：仓库一键构建、部署、路由与 TLS**

面向自托管场景的部署平台，内置 CI/CD：将 GitHub 仓库、本地目录或预构建产物接入后，自动检测技术栈、构建镜像或裸发布、以容器或受管进程运行，并通过 OpenResty 边缘做反向代理与 Let's Encrypt 证书签发。支持 push-to-deploy、预览环境、回滚、数据库/域名/SSL/CDN/邮件/备份管理。提供桌面应用、Web 面板、CLI、JS/TS SDK 四种接口，另有 MCP 端点供 AI agent 调用（按路由授权、每次调用复查权限）。桌面模式仅本机运行控制面；push-to-deploy 与公网域名需常驻服务器或云版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 28,86 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 安装:npm 包 `openship` 月下载 1,777
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 端到端流水线：检测栈→构建→运行→路由+TLS→push-to-deploy
- 零配置文件即可检测框架、包管理器与端口，openship.json 可覆盖
- 桌面应用/Web 面板/CLI/SDK 四种接口，MCP 端点供 AI agent 使用
- 支持 Kubernetes (k3s) 与 Docker Swarm 集群部署

## 适用场景

- 把 GitHub 仓库推送到自托管服务器自动部署
- 为团队搭建带 CI/CD 与预览环境的私有 PaaS
- 在 VPS 上托管多应用并自动管理域名与证书
- 通过 AI agent 或 SDK 以代码方式管理部署

## 场景标签

 · 领域:开发运维/部署平台

## 证据(README 行号)

> L3:  Open-source, self-hostable deployment platform with built-in CI/CD.
> L176: An **MCP** endpoint (for AI agents) and a **REST API** round it out for automation. Only routes that opt in are ex

## 星数曲线

```mermaid
xychart-beta
    title "oblien/openship 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15348 --> 15621
    line [15370, 15373, 15379, 15380, 15385, 15393, 15397, 15403, 15405, 15412, 15421, 15437, 15463, 15479, 15485, 15487, 15500, 15524, 15528, 15546, 15564, 15570, 15586, 15587, 15593, 15599]
```

2026-11-20 15,370 → 2026-12-19 15,599（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `54e1ed546a1b` · [字段定义](../../DATASET.md)*
