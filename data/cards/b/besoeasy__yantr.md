# besoeasy/yantr

⭐ 221 · Vue · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/besoeasy/yantr) · [官网](https://yantr.org) · 个人维护

**给 homelab 用户的 Linux 自托管应用目录与一键部署工具**

以单个 rootless 容器运行的 Linux 自托管管理工具，内置 170+ 应用目录（Jellyfin、Nextcloud、Ollama、Pi-hole、n8n 等）。安装脚本自动配置 rootless Podman 与 systemd Quadlet，支持安装/更新/卸载一条命令完成，并以计时输出每步操作；通过 Web 仪表盘管理应用栈与主机资源（CPU、内存、磁盘、温度等）。要求 Linux + systemd 环境，不支持 Alpine（无 systemd Quadlet），安装时拒绝以 root 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装/更新/卸载，脚本逐步计时输出操作
- 100% rootless Podman 运行，无需 sudo，主机不改防火墙与 iptables
- 内置应用目录含 170+ 应用（Ollama、Jellyfin、Nextcloud 等）
- GHCR 多架构镜像（amd64/arm64），cosign 签名

## 适用场景

- 在家庭服务器或旧电脑上一键部署自托管应用
- 以普通用户身份管理容器应用栈，不改主机环境
- 通过仪表盘查看主机 CPU、内存、磁盘使用情况

## 场景标签

 · 领域:自托管/容器管理工具

## 证据(README 行号)

> L5: **One command, and you're self-hosting.**
> L11: Jellyfin · Nextcloud · Ollama · Pi-hole · n8n · **+170 more**
> L35: **Yantr is an app, not an OS.** It runs as a single rootless container on the machine you already have — laptop, Ra

## 星数曲线

```mermaid
xychart-beta
    title "besoeasy/yantr 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 193 --> 223
    line [195, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220, 221, 220, 221]
```

2026-11-07 195 → 2026-12-07 221（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `88b81afa96ed` · [字段定义](../../DATASET.md)*
