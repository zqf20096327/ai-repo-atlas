# besoeasy/airlock

⭐ 112 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/besoeasy/airlock) · 个人维护

**一条命令在隔离容器中运行 AI agent 和不可信代码**

基于 rootless Podman 的单 Bash 脚本 CLI，把当前项目目录挂载到 /workspace 的预配置容器中，容器外部的改动随容器销毁。提供 26 种即用即弃运行时（编程语言、Linux 发行版、安全工具、AI coding agents），支持 .airlock 项目配置、持久化 devbox、shell 补全与 SELinux 自动重标定。安装脚本按需安装 Podman，支持 Linux、macOS 与 WSL2。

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

- 26 种预配置运行时，含 AI coding agents 与安全扫描工具（gitleaks/trivy/semgrep）
- 默认即弃模式（--rm），工作区实时挂载，退出后容器外改动消失
- rootless Podman 隔离，附 SELinux 重标定与 --pids-limit 进程限制
- 零依赖单脚本 CLI，.airlock 文件声明运行时、端口、环境变量与网络选项

## 适用场景

- 在隔离环境中运行 AI coding agents，保护宿主机 SSH 密钥与 env 文件
- 运行不熟悉的项目脚本前先沙箱化
- 一次性构建、密钥扫描与漏洞扫描（gitleaks/trivy）
- 维护跨会话保留环境的持久 devbox

## 场景标签

`网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Airlock puts your project inside a preconfigured rootless Podman container. Your working directory stays available 
> L48: - **26 preconfigured runtimes** across programming languages, Linux distributions, security tools, and AI coding ag
> L53: - **Rootless and security-conscious** — uses rootless Podman, automatic SELinux relabeling, and process limits.

## 星数曲线

```mermaid
xychart-beta
    title "besoeasy/airlock 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-12", "2026-12-26"]
    y-axis "stars" 109 --> 113
    line [110, 111, 112, 112]
```

2026-11-27 110 → 2026-12-26 112（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `843022531756` · [字段定义](../../DATASET.md)*
