# microsoft/quicksand

⭐ 446 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**为 AI agent 提供零依赖的隔离 Linux 虚拟机沙箱**

微软出品的 Python 库，通过内置 QEMU 与共享 guest 内核，为 AI agent 提供硬件级隔离的 Linux 虚拟机，无需 Docker daemon 或 root 权限。可直接拉取并启动 Docker Hub、GHCR 等 OCI 镜像，提供异步 Python API 控制执行、网络隔离、主机目录挂载、快照恢复与检查点回滚，并附 alpine/ubuntu/desktop/agent/cua 六个预置沙箱包。macOS、Windows、Linux 均可从 PyPI 安装；四个较大镜像依赖 GHCR 在线拉取。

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

- 零系统依赖：内置 QEMU 与内核，免 Docker daemon、免 root
- 直接启动任意 Docker/OCI 镜像（docker://、GHCR、distroless/scratch）
- 网络默认隔离，支持双向端口转发与 NetworkMode.FULL
- save/checkpoint/revert 支持跨机器恢复与状态回滚

## 适用场景

- 给 coding agent 提供隔离执行环境
- 跑不可信命令前做检查点，出错即回滚
- 给多个 agent 在同一 VM 中分配独立 Linux 用户
- 沙箱内驱动带浏览器的桌面环境做自动化操作

## 场景标签

 · 领域:AI agent 基础设施/沙箱运行时

## 证据(README 行号)

> L10: **Quicksand gives AI agents hardware-isolated Linux VMs with zero system dependencies.** Install from PyPI on macOS
> L14: - **external-sandbox:** Tools for running coding agents against external sandboxes.
> L44: pip install 'quick-sandbox[agent]'           # AgentSandbox (GHCR OCI-backed)

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 350 --> 454
    line [358, 410, 411, 417, 425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444, 445, 446, 446]
```

2026-11-07 358 → 2026-12-08 446（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e0294c677d97` · [字段定义](../../DATASET.md)*
