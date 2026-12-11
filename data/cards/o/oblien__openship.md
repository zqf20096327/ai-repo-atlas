# oblien/openship

⭐ 15,524 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/oblien/openship) · [官网](https://openship.io) · 组织维护

**自托管部署平台：指向仓库即构建、发布、路由并终止 TLS**

开源自托管部署平台，内置 CI/CD：读取仓库的 package.json、框架配置与 lockfile 自动识别技术栈，构建为 Docker 镜像或裸发布产物，以容器或受管进程运行，经 OpenResty 边缘做反向代理并签发 Let's Encrypt 证书。支持桌面应用、Web 仪表盘、CLI、JavaScript/TS SDK 四种接口，并提供 MCP 端点供 AI agent 调用与 GitHub webhook 推送部署。数据库、域名、SSL、CDN、邮件、备份在同一处管理。自托管免费，需 Node 22+。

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

- 零配置文件部署：自动检测技术栈、包管理器、构建/启动命令与端口
- 快照冻结部署配置，重部署与回滚按原样重放
- OpenResty 边缘自动域名路由与 Let's Encrypt 证书签发
- MCP 端点面向 AI agent，按路由选择性暴露工具并校验权限

## 适用场景

- 把 GitHub 仓库推送后自动构建部署到自己的 VPS
- 团队内自托管管理多台服务器的应用发布与回滚
- 用 Docker Compose 原样部署已有编排文件

## 场景标签

 · 领域:开发运维/部署平台

## 证据(README 行号)

> L3:  Open-source, self-hostable deployment platform with built-in CI/CD.
> L174: An **MCP** endpoint (for AI agents) and a **REST API** round it out for automation. Only routes that opt in are ex

## 星数曲线

```mermaid
xychart-beta
    title "oblien/openship 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15243 --> 15549
    line [15268, 15289, 15319, 15331, 15338, 15351, 15361, 15370, 15373, 15379, 15380, 15385, 15393, 15397, 15403, 15405, 15412, 15421, 15437, 15463, 15479, 15485, 15487, 15500, 15524, 15524]
```

2026-11-12 15,268 → 2026-12-11 15,524（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `12e1de378cc0` · [字段定义](../../DATASET.md)*
