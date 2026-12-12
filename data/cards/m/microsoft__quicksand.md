# microsoft/quicksand

⭐ 449 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**给 AI agent 提供零依赖硬件隔离 Linux VM 沙箱**

面向运行 AI agent 的开发者，提供基于 QEMU 的硬件隔离 Linux 沙箱：通过 PyPI 安装后无需 Docker daemon 或 root 权限，即可启动任意 Docker/OCI 容器镜像。核心机制为异步 Python API，控制执行、网络隔离（NetworkPolicy 预设与自定义出入站规则）、主机目录挂载、双向端口转发、多 Linux 用户、快照/恢复与 checkpoint 回滚；内置 QEMU 与共享 guest kernel，并提供 headless 与桌面（Xfce4+浏览器）等六种预构建沙箱包，支持 VM 状态保存后跨机加载。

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

- 零系统依赖启动 Docker/OCI 镜像，无需 Docker daemon 或 root 权限
- NetworkPolicy 网络防火墙策略（deny_all/public/lan 预设与 Egress/Ingress 规则）
- checkpoint/revert 与跨机 save/load 的 VM 状态管理
- 六种预构建沙箱包，含带 Xfce4 桌面与浏览器的 desktop/cua 镜像

## 适用场景

- 为编码 agent 提供隔离执行环境
- 限制沙箱可访问的域名、IP 与端口
- 执行高风险命令前打 checkpoint，出错后回滚
- 在 macOS/Windows/Linux 上无 Docker 环境运行容器镜像

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Quicksand gives AI agents hardware-isolated Linux VMs with zero system dependencies.** Install from PyPI on macOS
> L14: - **external-sandbox:** Tools for running coding agents against external sandboxes.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 408 --> 452
    line [411, 417, 425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444, 445, 446, 449, 449]
```

2026-11-13 411 → 2026-12-12 449（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `bdcd306cc221` · [字段定义](../../DATASET.md)*
