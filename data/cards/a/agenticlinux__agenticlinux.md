# agenticlinux/agenticlinux

⭐ 64 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/agenticlinux/agenticlinux) · [官网](https://agenticlinux.github.io/) · 组织维护

**为运行 AI agent 预装的 Linux 桌面发行版**

基于 Fedora 45 / CentOS Stream 10 bootc 镜像的 Linux 桌面发行版，以容器镜像形式发布，更新原子化且可回滚。首次启动即预装 llmman（本地运行模型或连接托管 provider）、Docker Engine（rootful/rootless）、Docker Sandboxes、OpenShell、Kata Containers 等隔离运行环境，以及 QEMU/KVM、GPU 运行时（Vulkan/ROCm/NVIDIA CUDA）和开发者工具集。镜像本身不含 agent，用户按需通过 npm 安装；系统默认不睡眠以保持 agent 持续运行。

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

- bootc 容器镜像形式发布，原子更新与一键回滚
- 预装 llmman 支持本地模型运行与任意 provider 接入
- Docker Sandboxes、OpenShell、Kata Containers 多层 agent 隔离机制
- 默认禁用挂起/休眠，支持 x86_64 与 aarch64 及 16k/64k 内核变体

## 适用场景

- 在一台机器上并排运行多个 AI agent 并监控其用量
- 通过 llmman 让 agent 在本地模型或托管 provider 之间切换
- 在沙箱/轻量虚拟机中隔离运行不受信任的 agent
- 在单机 GPU Kubernetes 集群上运行工作负载

## 场景标签

 · 领域:操作系统/AI 基础设施

## 证据(README 行号)

> L5: A Linux desktop built for working with AI agents. The agents themselves are not in
> L9: Chrome, llmman to run models locally or
> L22: AgenticLinux is a bootc image: the whole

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a7dc495d3e43` · [字段定义](../../DATASET.md)*
