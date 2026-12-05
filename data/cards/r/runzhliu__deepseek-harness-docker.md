# runzhliu/deepseek-harness-docker

⭐ 202 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness（DSH）提供 Docker/K8s 云上部署封装**

社区项目，将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 镜像，并提供 Docker Compose、Rootless Podman 与 Helm Chart 三类部署路径。默认镜像含非 root Node.js 24 运行时、Web UI 与可视 Chromium/noVNC 桌面；数据通过 dsh-home 卷与工作区挂载分离持久化；提供 bubblewrap 沙箱变体与可选 Caddy 局域网入口。不修改 DSH 源码，跟踪上游版本发布。定位是企业内部把 Agent 实例部署到云端运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker Hub / GHCR 双架构镜像（linux/arm64、linux/amd64）
- Docker Compose、Rootless Podman、Helm StatefulSet 三种部署方式
- 非 root UID 1000、只读根文件系统、drop ALL 等容器加固配置
- 可选 bubblewrap 沙箱后端与 Caddy HTTPS+Basic Auth 局域网入口

## 适用场景

- 企业内部把 DSH Agent 实例部署到 Kubernetes 按任务运行
- 在本地用 Docker Compose 快速跑起带 Web UI 的 DSH 环境
- 没有 Landlock 内核的宿主上用 bubblewrap 变体运行 Agent 沙箱
- 局域网内通过 HTTPS 受保护入口访问 DSH Web UI

## 场景标签

 · 领域:AI Agent 运行环境/云原生部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口
> L156: Harness 的 profile、模型设置、凭据、会话和 Workspace 索引都具有状态。单用户 Web 又不适合在没有会话协调的情况下横向扩容。因此 Helm Chart 固定一个 StatefulSet 副本：稳定地挂

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 116 --> 209
    line [142, 123, 157, 162, 163, 168, 170, 173, 174, 176, 179, 182, 181, 182, 183, 187, 190, 192, 194, 195, 197, 198, 199, 201, 202, 202]
```

2026-11-02 142 → 2026-12-05 202（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `67a738b540d4` · [字段定义](../../DATASET.md)*
