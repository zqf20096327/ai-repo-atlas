# runzhliu/deepseek-harness-docker

⭐ 226 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DeepSeek Harness (DSH) 提供云上 Docker/Kubernetes 部署封装**

将官方 DSH npm 发行物（@deepseek-ai/dsh）封装为可复现的容器运行环境，不修改上游源码。提供 Dockerfile、Compose、Rootless Podman 与 Helm Chart 四种部署路径，镜像内置非 root Node.js 24 运行时、可视 Chromium/noVNC 桌面与 Web UI；通过 Cordis overlay 解决回环监听与容器端口映射，将配置、凭据、会话持久化到 dsh-home 卷。默认仅回环发布，定位本机单用户开发环境，可选 Caddy 受保护局域网入口，公网暴露不在支持范围。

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

- 封装官方 npm 发行物，不修改 DSH 源码，固定版本基线
- 提供 Docker Compose、Rootless Podman、Helm 三种部署方式及双架构镜像
- 无 Landlock 内核时可选 bubblewrap 沙箱后端
- 可选 Caddy HTTPS + Basic Auth 的局域网入口

## 适用场景

- 企业内部把 DSH Agent 运行环境部署到云上并按任务创建实例
- 在无 DSH 官方容器化方案时用 Compose 快速起一个本机 Web 环境
- 用 Helm 在 Kubernetes 上以 StatefulSet 方式管理带状态的 Agent 实例

## 场景标签

 · 领域:LLM 基础设施/Agent 运行时部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 192 --> 230
    line [195, 197, 198, 199, 201, 202, 204, 205, 208, 210, 211, 212, 213, 214, 216, 218, 221, 223, 225, 227, 226]
```

2026-11-28 195 → 2026-12-27 226（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `67a7b158edea` · [字段定义](../../DATASET.md)*
