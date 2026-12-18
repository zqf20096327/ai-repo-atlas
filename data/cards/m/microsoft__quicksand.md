# microsoft/quicksand

⭐ 455 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**让 AI 代理在本地硬件隔离 VM 中运行 Docker 镜像的沙箱库**

Microsoft 出品的 Python 沙箱库：无需 Docker、WSL2、root 权限或云账号，即可在 macOS/Windows/Linux 上将任意 Docker/OCI 镜像作为 Linux VM 启动，基于 QEMU 提供硬件级隔离。提供 Python API 与 CLI 两种用法，支持目录挂载、网络策略（默认拒绝出站、域名白名单）、双向端口转发、多 Linux 用户、checkpoint/revert、保存加载，以及带 Xfce4 桌面/浏览器的预构建镜像包。面向需要为代理提供隔离执行环境的开发者，文档含用 OpenAI Responses API 构建代理沙箱循环的指南。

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

- 单 Python 依赖，无需 Docker/WSL2/root 即可启动硬件隔离 VM
- 默认离线启动，支持域名白名单、防火墙策略与双向端口转发
- checkpoint/revert 与保存/加载，实验出错可回滚
- 六个预构建沙箱包，含 AgentSandbox 与带浏览器桌面的 CuaSandbox

## 适用场景

- 为 AI 代理提供本地隔离执行环境，避免危险命令影响宿主机
- 无需 Docker 环境即可让用户运行容器化 Python 工具
- 在沙箱内试运行不可信依赖包，出错后回滚到检查点
- 通过网络策略限制代理可访问的域名与端口

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Run Docker images as Linux VMs with a single Python dependency. No Docker required.**
> L12: With `quick-sandbox`, your app or AI agent can boot hardware-isolated VMs on macOS, Windows, and Linux. Your users 
> L35: - **Sandbox AI agents locally with real VMs:** Ship hypervisor isolation directly inside your agent package. Sandbo

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 422 --> 458
    line [425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444, 445, 446, 449, 450, 451, 453, 454, 455]
```

2026-11-19 425 → 2026-12-18 455（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d508678fb5bb` · [字段定义](../../DATASET.md)*
