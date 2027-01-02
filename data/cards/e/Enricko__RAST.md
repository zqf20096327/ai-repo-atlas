# Enricko/RAST

⭐ 116 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Enricko/RAST) · [官网](https://runrast.com) · 个人维护

**自托管 Linux 服务器 Web 桌面，含内置 AI 助手**

以单个 Rust 二进制交付的自托管 Web 桌面，把 Linux 服务器变成浏览器中的桌面环境：文件管理（配额、过期分享链接）、邮件、Docker Compose 部署、浏览器终端、资源监控、备份、NAS 式权限与活动日志。AI 部分为 App Center 中的 RAST AI：接入用户提供的模型（API key 或账号登录、round robin）、带沙箱浏览器与工具、在 WordCraft 窗口内写作。需 Linux systemd，Docker 为可选；源码构建需 Node.js 22+ 与 Rust。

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

- 单二进制内嵌前端与 SQLite，无 Node.js 或外部数据库依赖
- 浏览器内多设备同步桌面：窗口、任务栏、协作指针
- RAST AI 支持 26 个模型供应商、记忆、技能与沙箱浏览器
- NAS 式访问控制：用户组、共享目录规则与 Effective Access 检查器

## 适用场景

- 把家用服务器变成多人可用的自托管 Web 桌面
- 管理服务器文件、邮件、Docker Compose 与备份
- 在自托管办公应用中接入自有模型账号使用 AI 助手
- 给团队提供带权限控制的浏览器终端与文件共享

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Turn any Linux server into a fast, self-hosted web desktop — shipped as a single Rust binary.**
> L34: - **An AI assistant that works in your apps** — **RAST AI** chats with the models you connect, uses your files, a b
> L83: |**RAST AI**|An AI assistant for every account: 26 model providers (API keys or plan sign-ins, several accounts eac

## 星数曲线

```mermaid
xychart-beta
    title "Enricko/RAST 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 120
    line [69, 92, 98, 109, 110, 111, 112, 113, 115, 116, 116]
```

2026-12-06 69 → 2027-01-02 116（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `291c90b52873` · [字段定义](../../DATASET.md)*
