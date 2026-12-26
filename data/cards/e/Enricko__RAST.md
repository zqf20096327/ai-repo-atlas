# Enricko/RAST

⭐ 112 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Enricko/RAST) · [官网](https://runrast.com) · 个人维护

**给 Linux 服务器用户的自托管网页桌面：文件/邮件/Docker/终端一体管理**

以单个 Rust 二进制（Axum + 内嵌前端 + SQLite）交付的自托管 web desktop，覆盖文件管理、自有域名邮件、实时资源监控、Docker Compose 栈部署、浏览器终端、NAS 级权限与活动日志。App Center 提供签名目录下的语言运行时与应用安装、更新与回滚。其中 RAST AI 可接入 26 个模型提供商，支持多账号轮询、agent 技能、跨会话记忆与沙盒浏览器，并能在 WordCraft 等应用内写作。要求 Linux x86_64/aarch64 + systemd；项目处于 pre-1.0，API 与数据格式可能变动。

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

- 单二进制部署，服务器端无需 Node.js 与外部数据库
- RAST AI 接入 26 个模型提供商，带技能、记忆与沙盒浏览器
- NAS 级访问控制：组、共享文件夹规则、Effective Access 检查器
- 每个发布提供 SHA256SUMS 与 Sigstore 构建来源证明

## 适用场景

- 在 homelab 服务器上自托管文件、邮件与终端访问
- 通过浏览器窗口管理 Docker Compose 应用栈
- 按用户/组分配存储配额与应用权限并审计操作
- 在文档应用内让 AI 助手基于服务器文件写作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Turn any Linux server into a fast, self-hosted web desktop — shipped as a single Rust binary.**
> L34: - **An AI assistant that works in your apps** — **RAST AI** chats with the models you connect, uses your files, a b
> L63: |**RAST AI**|An AI assistant for every account: 26 model providers (API keys or plan sign-ins, several accounts eac

## 星数曲线

```mermaid
xychart-beta
    title "Enricko/RAST 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65 --> 116
    line [69, 92, 98, 109, 110, 111, 112]
```

2026-12-06 69 → 2026-12-26 112（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `39363537a773` · [字段定义](../../DATASET.md)*
