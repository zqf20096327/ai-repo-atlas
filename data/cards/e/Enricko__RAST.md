# Enricko/RAST

⭐ 115 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Enricko/RAST) · [官网](https://runrast.com) · 个人维护

**给 Linux 服务器管理员的单二进制自托管 Web 桌面（含 AI 助手）**

以单个 Rust 二进制交付的自托管 Web 桌面，面向在 Linux 服务器上工作的人：文件管理、自域名邮件、Docker Compose 部署、浏览器终端、资源监控、NAS 级权限（组/共享文件夹/有效访问检查器）、备份中心与 App Center（运行时与应用签名目录）。内置 SQLite，服务器上无需 Node.js 或外部数据库。RAST AI 作为可选应用接入 26 个模型提供商，可在 WordCraft 等应用内写作；另有沙箱浏览器与 DB Studio。安装用官方脚本，监听 127.0.0.1:8720。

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

- 单二进制安装，前端嵌入、内置 SQLite，服务器不运行 Node.js
- NAS 级访问控制：组、共享文件夹规则、Effective Access 检查器与活动日志
- RAST AI 接入 26 个模型提供商，支持 API key/计划登录与 round robin
- App Center 提供签名目录的运行时与应用安装、更新与回滚

## 适用场景

- 把家庭服务器变成多人使用的浏览器桌面
- 自托管文件共享、邮件与 Docker 应用并集中管理
- 给团队账号分配受控的终端与根权限访问
- 在应用内让 AI 助手读写自己的文件与文档

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Turn any Linux server into a fast, self-hosted web desktop — shipped as a single Rust binary.**
> L34: - **An AI assistant that works in your apps** — **RAST AI** chats with the models you connect, uses your files, a b
> L78: |**RAST AI**|An AI assistant for every account: 26 model providers (API keys or plan sign-ins, several accounts eac

## 星数曲线

```mermaid
xychart-beta
    title "Enricko/RAST 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 65 --> 119
    line [69, 92, 98, 109, 110, 111, 112, 113, 115]
```

2026-12-06 69 → 2026-12-31 115（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `156abcd2fa14` · [字段定义](../../DATASET.md)*
