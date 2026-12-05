# runzhliu/deepseek-harness-docker

⭐ 202 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供社区 Docker/Kubernetes 打包与部署**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 镜像，提供 Docker Compose、Rootless Podman 与 Helm Chart 三条部署路径，面向需要把 Agent 运行环境部署到云上的企业用户。镜像内置 Web UI、非 root Node.js 24 运行时与可视 Chromium/noVNC 桌面，通过 dsh-home 命名卷/PVC 持久化会话与配置，默认端口仅发布到宿主回环地址，可选 Caddy HTTPS + Basic Auth 局域网入口；不修改 DSH 源码，按官方 npm 版本固定基线。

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

- 封装官方 npm 发行物，提供 Docker Hub / GHCR 双架构镜像
- Compose、Rootless Podman、Helm（StatefulSet + PVC + NetworkPolicy）三种部署方式
- 非 root 运行、只读根文件系统、cap_drop ALL 等容器加固配置
- 无 Landlock 内核时提供 bubblewrap 沙箱后端变体

## 适用场景

- 在云上按任务部署独立的 DeepSeek Harness Agent 实例
- 企业内网通过 Compose 或 Helm 运行带 Web UI 的 Agent 环境
- NAS 等无 Landlock 内核主机上以 bubblewrap 变体运行 Agent 沙箱

## 场景标签

 · 领域:LLM 基础设施/容器化部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cbc15381a0a4` · [字段定义](../../DATASET.md)*
