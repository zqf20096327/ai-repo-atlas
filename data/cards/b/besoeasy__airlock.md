# besoeasy/airlock

⭐ 111 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/besoeasy/airlock) · 个人维护

**为开发者提供一次性容器沙箱运行 AI agent 与不可信代码**

Airlock 用一条命令把项目放入预配置的 rootless Podman 容器：工作目录挂载到 /workspace，容器外的改动随容器销毁，SSH 密钥与 dotfiles 留在主机。支持一次性沙箱与持久 devbox 两种模式，内置 26 个预配置运行时，涵盖编程语言、Linux 发行版、安全工具与 AI coding agents。安装脚本会按需安装 Podman，CLI 本身是单个 Bash 脚本，支持 Linux、macOS 与 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令启动一次性 rootless Podman 容器沙箱
- 26 个预配置运行时，包含 AI coding agents
- 工作目录实时挂载，主机与容器同步编辑
- 无依赖 CLI：单个 Bash 脚本实现

## 适用场景

- 隔离运行不熟悉的第三方项目脚本
- 在不污染主机的前提下运行构建与安全扫描
- 为多个 AI agent 提供相互隔离的运行环境
- 用持久 devbox 保留跨会话的开发环境

## 场景标签

 · 领域:开发者工具/容器沙箱

## 证据(README 行号)

> L15: Airlock puts your project inside a preconfigured rootless Podman container. Your working directory stays available 
> L17: Use a throwaway sandbox for one-off builds and scans, or create a persistent devbox when you want to keep your envi
> L48: - **26 preconfigured runtimes** across programming languages, Linux distributions, security tools, and AI coding ag

## 星数曲线

```mermaid
xychart-beta
    title "besoeasy/airlock 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-21", "2026-12-07", "2026-12-08"]
    y-axis "stars" 107 --> 112
    line [108, 109, 110, 111, 111]
```

2026-11-08 108 → 2026-12-08 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `013eb31a074a` · [字段定义](../../DATASET.md)*
