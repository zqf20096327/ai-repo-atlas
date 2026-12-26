# runzhliu/deepseek-harness-docker

⭐ 227 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**将 DeepSeek Harness (DSH) 封装为 Docker/K8s 可部署运行环境**

社区项目，将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 镜像，不修改 DSH 源码。提供 Docker Compose、Rootless Podman、Helm（单副本 StatefulSet+PVC）三种部署方式，默认含 Web UI、非 root Node.js 24 运行时与可视 Chromium/noVNC 桌面，可选 Caddy HTTPS 局域网入口与 bubblewrap 沙箱变体。默认仅回环发布、面向本机单用户开发环境，公网暴露不在支持范围内。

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

- 封装官方 npm 发行物为 Docker 镜像（Docker Hub/GHCR 双架构，arm64/amd64）
- Docker Compose、Rootless Podman、Helm 三种部署方式
- 默认回环端口发布，可选 Caddy HTTPS + Basic Auth 局域网入口
- 非 root UID 1000、只读根文件系统、drop ALL 等容器加固

## 适用场景

- 把 DeepSeek Harness 部署到云上按任务创建 Agent 实例
- 用 Helm 在 Kubernetes 中以 StatefulSet 运行单个 Agent 实例并持久化会话
- 在本机以容器方式运行带 Web UI 和 Chromium 的 DSH 环境

## 场景标签

 · 领域:AI Agent 基础设施/云原生部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 191 --> 230
    line [194, 195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 225, 227]
```

2026-11-27 194 → 2026-12-26 227（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3c1ffe3af08f` · [字段定义](../../DATASET.md)*
