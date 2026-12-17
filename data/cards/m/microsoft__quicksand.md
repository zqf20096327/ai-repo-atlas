# microsoft/quicksand

⭐ 455 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**面向 AI agent 的单依赖沙箱库：以 VM 方式运行容器镜像**

Quicksand 是微软开源的 Python 库，提供 Sandbox 类在 macOS/Windows/Linux 上以单个 Python 依赖启动硬件隔离的 Linux 虚拟机，无需 Docker、WSL2、root 权限或云账户。支持从 Docker Hub/GHCR/任意 OCI registry 拉取镜像、PyPI wheel 打包镜像离线启动、目录挂载、网络策略（默认断网、域名/IP 白名单、双向端口转发）、多 Linux 用户、checkpoint/revert、Xfce4 桌面控制，并提供六个预配置沙箱包。文档含基于 OpenAI Responses API 的宿主侧 agent 循环指南。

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

- 单 Python 依赖启动硬件隔离 VM，无需 Docker/root/WSL2
- 拉取任意 Docker/OCI 镜像，或以 PyPI wheel 分发自定义镜像离线启动
- 默认断网的网络策略：域名/IP/端口级 egress/ingress 规则与双向端口转发
- checkpoint/revert、save/load 与多 Linux 用户隔离

## 适用场景

- 在本地为 AI agent 提供隔离的执行环境
- 给用户分发零配置的容器化 Python 工具
- 危险命令执行前打 checkpoint，出错后回滚
- 需要浏览器/桌面的 agent 计算机操作场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: With `quick-sandbox`, your app or AI agent can boot hardware-isolated VMs on macOS, Windows, and Linux. Your users 
> L35: - **Sandbox AI agents locally with real VMs:** Ship hypervisor isolation directly inside your agent package. Sandbo
> L252: |Sandboxing an AI Agent|Host-side agent loop with OpenAI Responses API|—|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 414 --> 457
    line [417, 425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444, 445, 446, 449, 450, 451, 453, 454]
```

2026-11-18 417 → 2026-12-17 454（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2d9189dcf6ea` · [字段定义](../../DATASET.md)*
