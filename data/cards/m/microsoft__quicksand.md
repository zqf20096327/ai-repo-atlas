# microsoft/quicksand

⭐ 454 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**让 Python 应用/AI agent 无需 Docker 即可启动沙箱 VM 的库**

一个 Python 库：将 Docker/OCI 容器镜像在硬件隔离的 Linux 虚拟机中启动，用户安装该包时无需 Docker daemon、WSL2、root 权限或云账号，支持 macOS/Windows/Linux。镜像可从 Docker Hub、GHCR 等注册表按需拉取，或以 PyPI wheel 形式离线分发。内置网络策略（默认离线、域名白名单、端口双向转发）、checkpoint/revert、多 Linux 用户、目录挂载与 Xfce4 桌面控制；提供 Alpine/Ubuntu/Agent/Cua 等 6 个预构建沙箱包，底层使用 QEMU。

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

- 无需 Docker daemon/root 即可从 Python 启动 OCI 容器镜像的 VM
- 沙箱默认离线启动，支持域名/IP 出站白名单与双向端口转发
- checkpoint/revert 全 VM 状态回滚，磁盘状态可保存并跨机器加载
- 预构建 6 个沙箱包，含带 Playwright/Chromium 的 CuaSandbox

## 适用场景

- 在本地用真实 VM 隔离运行 AI agent 的代码执行
- 发布带容器化工具的 Python 包而用户零环境配置
- 实验性操作前打快照，出错后回滚 VM 状态

## 场景标签

 · 领域:开发工具/沙箱运行时

## 证据(README 行号)

> L10: **Run any Docker container from Python, without requiring Docker on your users' machines.**
> L12: Add `quick-sandbox` as a Python dependency and your app or AI agent can boot hardware-isolated Linux VMs on macOS, 
> L29: - **Sandbox AI agents locally with real VMs:** Ship hypervisor isolation directly inside your agent package. Sandbo

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 407 --> 457
    line [411, 417, 425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444, 445, 446, 449, 450, 451, 453]
```

2026-11-17 411 → 2026-12-16 453（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `abf9e9f96dcc` · [字段定义](../../DATASET.md)*
