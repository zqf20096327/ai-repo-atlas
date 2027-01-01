# runzhliu/deepseek-harness-docker

⭐ 239 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness（DSH）提供 Docker/Kubernetes 社区打包部署**

将官方 npm 发行物 @deepseek-ai/dsh 封装为可复现的 Docker 镜像，提供 Docker Compose、Rootless Podman 与 Helm（StatefulSet+PVC）三种部署路径，面向需要把 Agent 运行环境部署到云端、按任务创建实例的企业内部 Agent 化场景。镜像内置非 root Node.js 24 运行时、Web UI 与可视 Chromium/noVNC 桌面，支持 Headless CLI；通过回环端口 TCP 中继、Caddy LAN overlay（HTTPS+Basic Auth）处理网络安全，显式管理 DSH_HOME 数据持久化边界，不修改 DSH 源码，每日工作流跟踪上游版本。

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

- Docker Hub/GHCR 双架构（amd64/arm64）镜像，提供 Compose、Rootless Podman、Helm 部署
- 非 root UID 1000、只读根文件系统、cap_drop ALL 等容器加固配置
- 无 Landlock 内核时可选 bubblewrap 沙箱后端变体
- SKILL.md 发布到腾讯云 SkillHub，供 Agent 辅助部署与排障

## 适用场景

- 把 DSH Agent 运行环境部署到 Kubernetes 并按任务创建实例
- 在无 Landlock 的 NAS/设备内核上用 bubblewrap 变体运行
- 本机单用户开发环境通过 Web UI 与容器内 Chromium 交互

## 场景标签

 · 领域:开发运维/容器化部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 198 --> 242
    line [201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 225, 227, 226, 227, 233, 237, 239]
```

2026-12-03 201 → 2027-01-01 239（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bd8911b3ad79` · [字段定义](../../DATASET.md)*
