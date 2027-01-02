# runzhliu/deepseek-harness-docker

⭐ 239 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness（DSH）Agent 运行时提供社区 Docker/Kubernetes 封装**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 镜像，不修改 DSH 源码，提供 Docker Hub/GHCR 双架构镜像、Docker Compose、Rootless Podman overlay 与 Helm Chart（StatefulSet + PVC）。默认含 Web UI、非 root Node.js 24 运行时与可视 Chromium/noVNC 桌面，可选插件市场、bubblewrap 沙箱变体与 Caddy HTTPS 局域网入口；默认仅发布回环端口，面向本机单用户开发环境，公网暴露不在支持范围。上游仍处预发布阶段，镜像需跟随官方版本迁移。面向需要把 DSH 部署到容器/云环境的用户。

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

- 提供 Docker Compose、Rootless Podman 与 Helm（StatefulSet/PVC/NetworkPolicy）多种部署方式
- 非 root（UID 1000）、只读根文件系统、drop ALL capabilities 的加固镜像
- DSH_HOME 持久化到命名卷，容器可重建而会话与配置保留
- 无 Landlock 内核时可选 bubblewrap 沙箱后端 overlay

## 适用场景

- 在 Docker/Kubernetes 中运行 DeepSeek Harness 的 Agent 实例
- 需要会话、配置随容器重建而保留的持久化部署
- 局域网内通过 HTTPS 受保护入口访问 DSH Web UI

## 场景标签

 · 领域:LLM 基础设施/Agent 运行时部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 199 --> 242
    line [202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 225, 227, 226, 227, 233, 237, 239, 239]
```

2026-12-04 202 → 2027-01-02 239（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `261e3ffbd1cd` · [字段定义](../../DATASET.md)*
