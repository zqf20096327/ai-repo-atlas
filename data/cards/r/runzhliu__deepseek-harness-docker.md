# runzhliu/deepseek-harness-docker

⭐ 216 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**给企业上云部署 DeepSeek Harness Agent 运行时的 Docker/Helm 封装**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 运行环境的社区项目：提供 Docker Hub/GHCR 双架构镜像、Docker Compose、Rootless Podman overlay 与 Helm Chart（单副本 StatefulSet + PVC），默认含 Web UI、非 root Node.js 24 运行时、Chromium/noVNC 桌面与 Headless CLI 入口。通过容器专用 Cordis overlay 解决监听地址限制而不修改 DSH 源码；默认仅回环发布，局域网访问需显式叠加 Caddy HTTPS + Basic Auth overlay，公网暴露不在支持范围。另提供无 Landlock 内核时的可选 bubblewrap 变体。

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

- Docker Compose / Rootless Podman / Helm 三套部署路径，双架构镜像
- 默认仅回环发布，可选 Caddy HTTPS + Basic Auth 局域网入口
- profile/凭据/会话/工作区持久化到命名卷，镜像可重建而状态保留
- 无 Landlock 内核时提供 bubblewrap 隔离后端 overlay

## 适用场景

- 把 DeepSeek Harness Agent 环境部署到云上并按需管理实例
- 在无 Landlock 的 NAS/旧内核上运行 Harness 沙箱
- 用 Helm 在 Kubernetes 中以 StatefulSet + PVC 稳定运行单用户 Agent

## 场景标签

 · 领域:LLM 基础设施/云原生部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口
> L156: Harness 的 profile、模型设置、凭据、会话和 Workspace 索引都具有状态。单用户 Web 又不适合在没有会话协调的情况下横向扩容。因此 Helm Chart 固定一个 StatefulSet 副本：稳定地挂

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 178 --> 219
    line [182, 181, 182, 183, 187, 190, 192, 194, 195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216]
```

2026-11-19 182 → 2026-12-18 216（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cda052dd5df1` · [字段定义](../../DATASET.md)*
