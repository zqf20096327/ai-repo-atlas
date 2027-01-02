# agenticlinux/agenticlinux

⭐ 64 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/agenticlinux/agenticlinux) · [官网](https://agenticlinux.github.io/) · 组织维护

**为运行 AI agent 预装的 Linux 操作系统镜像**

基于 Fedora 45 / CentOS Stream 10 bootc 构建的不可变 Linux 发行版，以容器镜像形式发布，支持原子更新与回滚。首次启动即提供 herdr（多 agent 并行运行）、CodexBar（用量监控）、llmman（本地模型运行与托管 provider 接入）、Docker Engine（rootful/rootless）、Docker Sandboxes、OpenShell、Kata Containers 等隔离运行环境，以及 GPU 运行时和 Kubernetes 组件。系统不内置任何 agent，由用户按需通过 npm 安装；提供 base/kde/gnome 等多个镜像变体的 ISO 网络安装器与 bootc switch 切换方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llmman 支持本地模型运行与任意托管 provider 接入
- Docker Sandboxes/OpenShell/Kata Containers 多级 agent 隔离机制
- bootc 容器镜像形态：原子更新与单命令回滚
- stateguard 提供 /var 下 agent 文件操作的撤销能力

## 适用场景

- 搭建专门运行多个 AI agent 的本地 Linux 环境
- 在隔离沙箱中运行 agent 执行文件操作
- 本地或托管模型驱动 Codex 等 agent 并监控用量

## 场景标签

 · 领域:操作系统/AI agent 基础设施

## 证据(README 行号)

> L5: A Linux OS built for working with AI agents. The agents themselves are not in
> L21: AgenticLinux is a bootc image: the whole

## 星数曲线

```mermaid
xychart-beta
    title "agenticlinux/agenticlinux 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-30 64 → 2027-01-02 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `696390136884` · [字段定义](../../DATASET.md)*
