# runzhliu/deepseek-harness-docker

⭐ 237 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**把 DeepSeek Harness 封装为 Docker/K8s 可部署镜像的社区项目**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 运行环境，提供 Docker Compose、Rootless Podman 与 Helm（StatefulSet+PVC）部署，附 Web UI、非 root Node.js 24 运行时与可视 Chromium/noVNC 桌面。面向需把 Agent 运行环境部署到云上、按任务创建实例的企业内部场景。镜像固定上游版本基线（0.4.0-rc.1），不修改 DSH 源码；默认仅回环发布，局域网访问需叠加 Caddy HTTPS/Basic Auth 入口，公网暴露不在支持范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Hub / GHCR 双架构镜像，支持 Compose、Rootless Podman 与 Helm 部署
- 非 root（UID 1000）、只读根文件系统、cap_drop ALL 等容器加固
- DSH_HOME 与 /workspace 分离持久化，容器可重建而会话与配置保留
- 无 Landlock 内核时提供可选 bubblewrap 沙箱后端 overlay

## 适用场景

- 把 DeepSeek Harness 部署到 Kubernetes，按任务创建独立 Agent 实例
- 在本机通过浏览器 Web UI 与容器内 Chromium 使用 Agent
- CI/Headless 场景下以环境变量注入凭据运行自动化任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 196 --> 240
    line [199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 225, 227, 226, 227, 233, 237]
```

2026-12-02 199 → 2026-12-31 237（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `15788547ce8f` · [字段定义](../../DATASET.md)*
