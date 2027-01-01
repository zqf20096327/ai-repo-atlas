# besoeasy/airlock

⭐ 112 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/besoeasy/airlock) · 个人维护

**给开发者的命令行沙盒：隔离运行 AI agent 与不可信代码**

一个 Bash 脚本实现的 CLI，用 rootless Podman 以一次性容器方式运行项目：仅把当前目录挂载到 /workspace，退出时 --rm 删除容器，宿主 home 目录与 SSH key、dotfiles 不进入容器。提供 26 个预置 runtime（10 种语言工具链、7 个 Linux 发行版、9 个安全/lint/agent 工具），通过 .airlock key=value 文件声明 runtime、ports、network、user、env 等配置，airlock enter <name> 可保留持久 devbox。平台限 Linux 与 WSL2，不支持 macOS；默认 network=host，README 声明其不是加固的安全边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Bash 脚本、26 个预置 runtime，无 YAML/daemon/宿主侧工具链
- 仅挂载当前目录，home、dotfiles、env 文件不进容器
- .airlock 声明式配置与持久 devbox（enter/list/delete）
- rootless Podman + --pids-limit 1024 + SELinux :z 自动处理

## 适用场景

- 在不熟悉的项目里运行脚本前先隔离一层
- 给 AI agent 一个可丢弃的运行环境
- 团队共享 .airlock 文件复现统一开发环境
- 临时需要某个语言工具链或安全扫描工具（kali/trivy/grype 等）

## 场景标签

 · 领域:开发者工具/安全隔离

## 证据(README 行号)

> L1: airlock — disposable dev sandboxes · rootless podman · 26 runtimes. instant, disposable development environments and
> L18: Installing every SDK, scanner, and test tool on a workstation leaves a long tail of version drift and half-configur
> L186: 2. **resolve.** Airlock requires Podman and has no Docker fallback. On SELinux-enforcing hosts it appends `:z` to 

## 星数曲线

```mermaid
xychart-beta
    title "besoeasy/airlock 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-12", "2027-01-01"]
    y-axis "stars" 109 --> 113
    line [110, 111, 112, 112]
```

2026-12-03 110 → 2027-01-01 112（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `39686e86826c` · [字段定义](../../DATASET.md)*
