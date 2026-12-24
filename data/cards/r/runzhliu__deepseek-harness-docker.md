# runzhliu/deepseek-harness-docker

⭐ 223 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**DeepSeek Harness 的社区 Docker/Kubernetes 部署封装**

将官方 npm 发行物 @deepseek-ai/dsh 封装为可复现的容器运行环境，不修改 DSH 源码。提供 Dockerfile、Docker Compose、Rootless Podman overlay 与 Helm Chart（StatefulSet + PVC），默认含 Web UI、非 root Node.js 24 运行时、Chromium/noVNC 桌面，可选 Caddy HTTPS 局域网入口与 bubblewrap 沙箱变体。面向需把 Agent 运行环境部署到云上的企业用户；上游处于预发布阶段，升级需按迁移说明核对。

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

- 提供 Docker Hub / GHCR 双架构镜像、Compose、Rootless Podman 与 Helm 多种部署方式
- 非 root（UID 1000）、只读根文件系统、drop ALL capabilities 的加固镜像
- dsh-home 卷与工作区分离持久化，容器可重建而会话与配置保留
- 可选 bubblewrap 后端处理无 Landlock 内核的沙箱场景

## 适用场景

- 在企业内网用 Docker Compose 部署独立的 Agent Web 实例
- 用 Helm 在 Kubernetes 上以 StatefulSet 运行有状态的 DSH 单副本
- 在无 Landlock 内核的主机上用 bubblewrap 变体运行沙箱
- 通过受保护的 Caddy HTTPS 入口从局域网访问 Web UI

## 场景标签

 · 领域:云原生/Agent 运行时部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 187 --> 226
    line [190, 192, 194, 195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 223]
```

2026-11-25 190 → 2026-12-24 223（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7c5de0b0d8a4` · [字段定义](../../DATASET.md)*
