# agenticlinux/agenticlinux

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/agenticlinux/agenticlinux) · [官网](https://agenticlinux.github.io/) · 个人维护

**为运行 AI agent 预装工具的 Linux 桌面发行版**

基于 Fedora 45 / CentOS Stream 10 的 bootc 容器镜像发行版，以 ISO 网络安装或 bootc switch 迁移，提供 KDE/GNOME/Sway 等多种桌面变体。首次启动即带 goose agent 及其桌面应用、llmman 本地/远程模型接入工具、rootful 与 rootless 双 Docker 守护进程、Docker Sandboxes、OpenShell、Kata Containers 沙箱，以及 QEMU/KVM、GPU K8s 组件。系统以容器镜像原子更新，stateguard 提供 /var 数据回滚，系统永不挂起以保持 agent 持续运行。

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

- bootc 容器镜像形态，原子更新与一条命令回滚
- 预装 goose、llmman，可本地模型或托管 provider 运行 agent
- Docker Sandboxes/OpenShell/Kata 多种 agent 隔离运行方式
- 系统禁用挂起，agent 可全天候运行

## 适用场景

- 在本机用本地或云端模型跑 AI agent
- 在沙箱中隔离运行不可信的 agent
- 搭建单机 GPU Kubernetes 集群跑负载

## 场景标签

 · 领域:操作系统/AI agent 基础设施

## 证据(README 行号)

> L5: A Linux desktop built for working with AI agents. Everything is there on
> L9: Chrome, llmman to run models locally or
> L22: AgenticLinux is a bootc image: the whole

## 星数曲线

```mermaid
xychart-beta
    title "agenticlinux/agenticlinux 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-30 64 → 2026-12-31 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `0f275a7de44b` · [字段定义](../../DATASET.md)*
