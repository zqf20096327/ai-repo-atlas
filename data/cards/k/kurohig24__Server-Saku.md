# kurohig24/Server-Saku

⭐ 56 · Dart · 推送 2026-12-20 · [GitHub](https://github.com/kurohig24/Server-Saku) · 个人维护

**手机上通过 SSH 管理 VPS：监控、文件、AI 运维一体的 Android 应用**

基于 Flutter/Dart 的 Android 应用，无需后端，通过 SSH 直接在手机上管理 VPS。功能覆盖实时仪表盘与后台监控告警、systemd/进程管理、SFTP 文件管理与传输队列、Nginx 网站向导与 SSL 证书、DNS/RDAP 查询、日志查看、playbook 编排、restic 加密备份、软件包与数据库管理、Docker Compose 一键部署等。AI 部分为 AI Ops Room：OpenCode 与 Hermes 助手提供流式对话、服务器上下文注入、命令风险分级与执行确认、多步计划与 MCP 管理。凭据本地存于 Android Keystore，支持 APK 安装或从源码构建。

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

- SSH 直连手机管理多台 VPS，凭据本地存 Android Keystore 并支持 host-key pinning
- AI Ops Room：OpenCode/Hermes 助手、命令风险分级审批、多步计划与 MCP 客户端管理
- SFTP 文件管理器、传输队列、归档解压与远程文本编辑
- App Store 覆盖 33 个服务器软件包，12 个 Docker Compose 应用一键部署

## 适用场景

- 在外出时用手机监控和重启服务器服务
- 通过 AI 助手在手机上诊断和执行服务器运维命令
- 用 SFTP 在手机上编辑和管理 VPS 上的文件
- 一键部署 WordPress、Nextcloud 等自托管应用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Kelola VPS lewat SSH langsung dari ponsel.
> L6:  Dashboard live, terminal, file manager SFTP, AI Ops, dan multi-server dalam satu aplikasi Flutter.
> L76: ### AI Ops
> L30: - 🔒 **Lokal-first** — tidak ada backend, tidak ada akun, tidak ada data yang dikirim ke server pengembang.

## 星数曲线

```mermaid
xychart-beta
    title "kurohig24/Server-Saku 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-12-20 54 → 2027-01-02 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9aeb058859be` · [字段定义](../../DATASET.md)*
