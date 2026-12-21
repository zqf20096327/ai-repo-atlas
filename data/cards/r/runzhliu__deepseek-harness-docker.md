# runzhliu/deepseek-harness-docker

⭐ 223 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**把 DeepSeek Harness Agent 运行时打包为 Docker/Kubernetes 可部署环境，面向企业云上 Agent 化**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 镜像，不修改 DSH 源码。提供 Docker Compose、Rootless Podman、Helm Chart（单副本 StatefulSet + PVC）等部署方式，镜像内置 Web UI、非 root Node.js 24 运行时、可视 Chromium/noVNC 桌面与 Headless CLI。默认仅发布宿主回环端口，局域网访问需显式叠加 Caddy HTTPS+Basic Auth overlay，公网暴露不在支持范围。上游仍处预发布阶段，各版本升级需按迁移说明处理数据卷与插件兼容性。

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

- 封装官方 npm 发行物并固定版本基线，不发布漂移的 latest 标签
- Docker Hub/GHCR 双架构镜像，支持 Compose、Rootless Podman、Helm 部署
- 默认 Web UI + Chromium/noVNC 桌面 + Headless CLI，配置/会话/凭据统一持久化到 dsh-home 卷
- 无 Landlock 内核时可选 bubblewrap 隔离后端 overlay

## 适用场景

- 企业内部把 DSH Agent 实例部署到云上按任务动态供给
- 在本地通过 Web UI 以容器方式运行 DeepSeek Harness
- 在 Kubernetes 上以 StatefulSet 管理带状态的 Agent 实例
- 无 root 权限环境下用 Podman 运行 Agent 工作区

## 场景标签

 · 领域:AI Agent 基础设施/容器化部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 179 --> 227
    line [183, 187, 190, 192, 194, 195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223]
```

2026-11-22 183 → 2026-12-21 223（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d0b8c11d4e37` · [字段定义](../../DATASET.md)*
