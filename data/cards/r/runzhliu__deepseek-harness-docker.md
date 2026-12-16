# runzhliu/deepseek-harness-docker

⭐ 213 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness（DSH）提供 Docker/Kubernetes 部署封装**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的容器镜像与 Compose/Helm 部署方案，不修改 DSH 源码。默认提供非 root 的 Node.js 24 运行时、Web UI 与可视 Chromium/noVNC 桌面，通过回环端口发布、TCP 中继与可选 Caddy 局域网入口处理 Web 监听安全；数据持久化到 dsh-home 卷，工作代码与内部状态分离。面向需要把 Agent 运行环境部署到云端、按实例管理的企业与个人开发者；定位为社区封装，上游仍处预发布阶段，升级需重新验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Docker Hub / GHCR 双架构镜像，提供 Compose、Rootless Podman 与 Helm（StatefulSet + PVC）部署
- 非 root UID 1000、只读根文件系统、cap_drop ALL 等加固配置，可选 bubblewrap 沙箱变体
- 默认仅回环发布端口；可选 Caddy HTTPS + Basic Auth 局域网入口
- 每日 Upstream 版本监视工作流跟踪官方 Release 与 npm 基线

## 适用场景

- 把 DSH Agent 运行环境部署到 Docker 或 Kubernetes 并持久化会话数据
- 在容器中通过浏览器操作 DSH Web UI 与内置 Chromium 桌面
- 为无 Landlock 内核的主机启用 bubblewrap 沙箱方案
- 通过 Headless 入口在 CI/批处理场景运行 DSH

## 场景标签

 · 领域:云原生部署/Agent 基础设施

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 173 --> 216
    line [176, 179, 182, 181, 182, 183, 187, 190, 192, 194, 195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213]
```

2026-11-17 176 → 2026-12-16 213（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9be77c53d848` · [字段定义](../../DATASET.md)*
