# Enricko/RAST

⭐ 109 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Enricko/RAST) · [官网](https://runrast.com) · 个人维护

**把 Linux 服务器变为自托管网页桌面的单二进制工具箱**

RAST 以单个 Rust 二进制将 Linux 服务器转为浏览器中的桌面环境：内置文件管理、邮件、终端、资源监控、Docker Compose 栈管理、备份中心与 NAS 式权限控制，前端嵌入且使用 SQLite，无需 Node.js 或外部数据库。通过 App Center 安装运行时、网页应用与 RAST AI 助手；AI 部分接入用户自配的 26 家模型供应商，可在 WordCraft 等应用内写作。要求 Linux x86_64/aarch64 且 systemd，Docker 可选；AGPL-3.0，pre-1.0 阶段 API 可能变动。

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

- 单 Rust 二进制，内嵌前端与 SQLite，服务器不运行 Node.js
- 内置 File Station、Mail、Terminal、Docker 管理等应用
- RAST AI 支持接入 26 家模型供应商，含代理技能、记忆与沙盒浏览器
- NAS 级访问控制：组、共享文件夹规则、Effective Access 检查器与活动日志

## 适用场景

- 家用服务器/homelab 上自托管文件与 NAS 式共享
- 在浏览器中统一管理服务器终端、Docker 栈与备份
- 为团队账户配置受控的应用运行时与文件权限
- 在自己域名的邮箱上收发邮件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Files, mail, live metrics, Docker Compose stacks, browser terminals, NAS-style permissions, an AI assistant that wor
> L34: - **An AI assistant that works in your apps** — **RAST AI** chats with the models you connect, uses your files, a b
> L63: |**RAST AI**|An AI assistant for every account: 26 model providers (API keys or plan sign-ins, several accounts eac

## 星数曲线

```mermaid
xychart-beta
    title "Enricko/RAST 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 65 --> 113
    line [69, 92, 98, 109]
```

2026-12-06 69 → 2026-12-18 109（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e7a0eb471d29` · [字段定义](../../DATASET.md)*
