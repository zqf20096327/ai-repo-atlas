# Enricko/RAST

⭐ 98 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Enricko/RAST) · [官网](https://runrast.com) · 个人维护

**把 Linux 服务器变成自托管网页桌面的单二进制管理套件**

以单个 Rust 二进制交付的自托管 Web 桌面：内置文件管理、域名邮箱、实时资源监控、Docker Compose 栈部署、浏览器终端、NAS 式权限控制、备份中心与 App Center。AI 部分为可选安装的 RAST AI 助手，接入用户自配的模型（API key 或登录），使用文件、沙箱浏览器与服务器工具，并可在 WordCraft 等应用内写入内容。服务器端不依赖 Node.js 与外部数据库，通过 systemd 服务运行，监听 127.0.0.1:8720。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制（Rust + Axum + 内嵌 SQLite），前端与 Docker worker 为独立进程
- RAST AI 支持 26 家模型提供方、多账号轮询、agent/skill 与会话记忆
- NAS 级访问控制：分组、共享文件夹规则、Effective Access 审查器与活动日志
- 发布附带 SHA256SUMS 与 Sigstore 构建来源证明

## 适用场景

- 在家用服务器上搭建文件、邮箱、终端一体的自托管桌面
- 通过网页界面部署和管理 Docker Compose 栈
- 给团队账号分配带配额与审计的共享存储
- 在自托管文档应用中调用接入模型的 AI 助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Files, mail, live metrics, Docker Compose stacks, browser terminals, NAS-style permissions, an AI assistant that wor
> L34: - **An AI assistant that works in your apps** — **RAST AI** chats with the models you connect, uses your files, a b
> L60: |**RAST AI**|An AI assistant for every account: 26 model providers (API keys or plan sign-ins, several accounts eac

## 星数曲线

```mermaid
xychart-beta
    title "Enricko/RAST 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 67 --> 100
    line [69, 92, 98, 98]
```

2026-12-06 69 → 2026-12-17 98（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cd8b47c453b9` · [字段定义](../../DATASET.md)*
