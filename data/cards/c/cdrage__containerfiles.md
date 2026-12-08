# cdrage/containerfiles

⭐ 41 · Shell · 推送 2026-11-03 · [GitHub](https://github.com/cdrage/containerfiles) · 个人维护

**个人容器镜像的 Containerfile 集合：AI、游戏服务器、bootc 等**

作者自用 Containerfile 的集合，镜像发布到 ghcr.io，也可 git clone 后用 podman build 或 docker build 自行构建。每个目录附说明与运行命令，内容涵盖 aviation-checklist、bootc（httpd、k3s 主/从节点、NVIDIA 驱动基础镜像）、hello/helloworld、hugo、加密日志工具 jrl、kasm 系列桌面应用（Chromium、OBS）等。bootc 类镜像用于可引导容器场景，kasm 类通过 Web VNC 运行桌面软件，部分容器注明无认证仅限本地使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 ghcr.io 预构建镜像，podman run 即可启动
- 支持 git clone 后用 podman/docker 自行构建
- bootc 类镜像支持可引导容器（含 k3s 主/从节点、NVIDIA GPU 基础镜像）
- kasm 目录提供基于 Web VNC 的桌面软件容器

## 适用场景

- 一键运行作者打包的各类容器化工具
- 搭建可引导的 k3s 集群节点
- 通过浏览器 VNC 运行 Chromium 或 OBS

## 场景标签

 · 领域:容器/基础设施工具

## 证据(README 行号)

> L10: All the Containerfiles I use.
> L18:  - You may also `git clone https://github.com/cdrage/containerfiles` and build it yourself (`podman build -t userna
> L14:  - `bootc` directories are special and are not pushed, they use Fedora bootc

## 星数曲线

```mermaid
xychart-beta
    title "cdrage/containerfiles 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-08 41 → 2026-12-08 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7f10ea54cde2` · [字段定义](../../DATASET.md)*
