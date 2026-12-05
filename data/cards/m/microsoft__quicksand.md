# microsoft/quicksand

⭐ 444 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/quicksand) · [官网](https://microsoft.github.io/quicksand/) · 组织维护

**为 AI agent 提供零依赖硬件隔离 Linux 沙箱 VM 的 Python 库**

面向 AI agent 场景的沙箱库：在 macOS/Windows/Linux 上从 PyPI 安装后，可无需 Docker daemon 和 root 直接以 VM 方式启动任意 Docker/OCI 容器镜像。通过异步 Python API 与 CLI 控制执行、网络隔离、宿主目录挂载、快照/回滚与保存/加载；默认内置 QEMU 与内核，也可换用系统 QEMU。另提供带浏览器桌面的镜像，以及预装 Python 工具链的 agent/CUA 镜像。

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

- 硬件隔离 Linux VM，零系统依赖（内置 QEMU，无需 Docker daemon 或 root）
- 直接启动 Docker Hub、GHCR 或任意 OCI registry 镜像，支持 pypi:// 打包镜像
- 网络默认隔离，支持双向端口转发、多 Linux 用户、checkpoint/revert 与跨机加载
- 桌面镜像提供 Xfce4 + 浏览器，可用 API 控制截屏、键鼠输入

## 适用场景

- 给 coding agent 提供隔离执行环境跑命令与装依赖
- 让 agent 操作带浏览器的图形桌面（截屏、键鼠控制）
- 实验性操作前打 checkpoint，出错后一键回滚
- 把配置好的 VM 环境保存后迁移到其他机器复用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Quicksand gives AI agents hardware-isolated Linux VMs with zero system dependencies.** Install from PyPI on macOS
> L12: ## 🤝 Notable Projects
> L195: |`quicksand-agent`|`quicksand install agent`|~330 MB|Ubuntu 24.04 + Python 3.12, uv, build-essential, requests, py

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/quicksand 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 350 --> 452
    line [402, 404, 358, 410, 411, 417, 425, 428, 431, 432, 433, 434, 436, 437, 438, 439, 442, 444]
```

2026-11-01 402 → 2026-12-05 444（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0428295994b4` · [字段定义](../../DATASET.md)*
