# kurohig24/Server-Saku

⭐ 55 · Dart · 推送 2026-12-20 · [GitHub](https://github.com/kurohig24/Server-Saku) · 个人维护

**安卓上的 VPS SSH 管理应用，含 AI Ops 助手**

用 Flutter 构建的 Android 应用，通过手机 SSH 管理 VPS：实时仪表盘（CPU/内存/磁盘/uptime）、多标签终端、SFTP 文件管理、systemd 服务与进程管理、Nginx 网站向导、SSL/Certbot 证书、DNS 查询、restic 备份、Playbook 编排、磁盘清理与 VPS 体检评分。AI 部分为 AI Ops Room：OpenCode 与 Hermes 助手、流式对话、自动服务器上下文、命令风险分类与执行前确认、MCP 管理与多步计划。数据全部本地存储，无后端，MIT 许可，提供多 ABI 预编译 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSH 直连手机管理 VPS：仪表盘、终端、SFTP、多服务器分组
- AI Ops Room：OpenCode/Hermes 助手、命令风险分类与审批、MCP 管理
- 本地优先设计：凭据存 Android Keystore，无后端无账号
- 内置 33 包应用商店、Docker Compose 一键部署 12 个应用

## 适用场景

- 在手机上随时查看和重启自己的 VPS 服务
- 让 AI 助手辅助诊断服务器问题并执行多步操作
- 管理 Nginx 网站、SSL 证书与域名 DNS 记录
- 用 restic 定时备份并恢复服务器快照

## 场景标签

 · 领域:DevOps/服务器管理

## 证据(README 行号)

> L5:  Kelola VPS lewat SSH langsung dari ponsel.
> L73: ### AI Ops
> L74: - **AI Ops Room** dengan asisten OpenCode & Hermes: chat streaming, konteks server otomatis,

## 星数曲线

```mermaid
xychart-beta
    title "kurohig24/Server-Saku 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 53 --> 56
    line [54, 55]
```

2026-12-20 54 → 2026-12-21 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7335b68030fd` · [字段定义](../../DATASET.md)*
