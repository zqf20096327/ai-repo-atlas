# runzhliu/deepseek-harness-docker

⭐ 204 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/runzhliu/deepseek-harness-docker) · 个人维护 · 中文 README

**为 DSH Agent 运行时提供 Docker/K8s 部署封装**

将官方 @deepseek-ai/dsh npm 发行物封装为可复现的 Docker 运行环境，供需要把 Agent 运行环境部署到云上、按任务创建实例的企业用户使用。提供 Docker Compose、Rootless Podman、Helm（单副本 StatefulSet + PVC）三种部署路径，镜像内置非 root Node.js 24 运行时、Chromium/noVNC 桌面、Web UI 与 Headless CLI，固定上游版本基线并跟踪官方 Release。限制：上游处于预发布阶段，默认仅回环访问，定位本机单用户开发环境，公网暴露不在支持范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Hub / GHCR 双架构镜像（linux/arm64、linux/amd64）与 Compose、Rootless Podman、Helm 三种部署方式
- 非 root UID 1000、只读根文件系统、cap_drop ALL、tini 信号转发的加固镜像
- DSH_HOME 数据卷与工作区 bind mount 分离，容器重建后会话与配置保留
- 无 Landlock 内核时提供 bubblewrap 后端变体

## 适用场景

- 在 Kubernetes 上部署和管理独立的 DeepSeek Harness Agent 实例
- 企业内部把 DSH 运行环境搬到云上并按需供给资源
- 在 NAS 或无 Landlock 内核的宿主上通过 bubblewrap 变体运行
- 通过受保护的局域网 HTTPS 入口从办公网访问 Web UI

## 场景标签

 · 领域:AI Agent 基础设施/容器化部署

## 证据(README 行号)

> L15: 本项目将官方 DSH npm 发行物封装为可复现的 Docker 运行环境，为通过 Kubernetes 部署和管理独立的 Agent 实例提供基础。默认提供 Web UI、非 root 的 Node.js 24 运行时与可视 C
> L67: DeepSeek Harness 不是 DeepSeek 模型权重或推理引擎，而是一套 TypeScript AI Agent Runtime。它把模型适配、会话、工具、权限、工作区、插件、Web UI 与 Headless 入口
> L69: 截至 2026-08-13，上游仓库还没有 Dockerfile、Compose 或 Kubernetes 清单；同时 `CONTRIBUTING.md` 明确表示暂不接受外部 Pull Request，并鼓励社区创建生态项目和教

## 星数曲线

```mermaid
xychart-beta
    title "runzhliu/deepseek-harness-docker 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 115 --> 212
    line [123, 157, 162, 163, 168, 170, 173, 174, 176, 179, 182, 181, 182, 183, 187, 190, 192, 194, 195, 197, 198, 199, 201, 202, 204]
```

2026-11-07 123 → 2026-12-07 204（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `332f004277da` · [字段定义](../../DATASET.md)*
