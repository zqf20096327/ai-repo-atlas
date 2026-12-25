# Big-Dao/dsh-plugin-wsl-env

⭐ 26 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Big-Dao/dsh-plugin-wsl-env) · [官网](https://github.com/Big-Dao/dsh-plugin-wsl-env#readme) · 个人维护 · 中文 README

**DSH 桌面编码代理的 WSL 插件：命令与文件在发行版内执行**

面向 Windows 上使用 DeepSeek Harness（DSH）桌面应用的开发者：插件将 shell 命令、文件读写与 GUI 终端路由进 WSL 2 发行版，UI 与模型调用留在 Windows，经单一 wsl.exe stdio 管道通信，不安装守护进程、不开监听端口。在发行版内用 bubblewrap + systemd 用户作用域实现内核级沙箱，支持 denyReads 隐藏 .ssh/.env、socket/网络隔离及三种权限模式；提供侧边栏 Policy Card 与 /wsl-doctor 一键诊断。限制：需 DSH ≥0.3.0-rc.1、WSL 2 与至少一个发行版；缺 bubblewrap 时 fail-closed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令与文件在发行版 ext4 内原生执行，避免 9p 跨界开销
- 发行版内 bubblewrap 沙箱与 denyReads 凭据隐藏，不可用时 fail-closed
- 零守护进程、零开放端口，单一 stdio 管道通信
- 侧边栏 Policy Card 可视化配置沙箱策略并一键安装 bubblewrap

## 适用场景

- 在 Windows 上用 DSH 桌面应用开发 WSL 2 中的代码仓库
- 需要编码代理在 Linux 登录 shell 中受限沙箱执行命令
- 单一桌面进程同时操作 Windows 与 WSL 文件夹

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run the Windows DeepSeek Harness desktop app natively inside WSL 2** — commands, files, and the GUI terminal execu
> L24: - **In-distro kernel sandboxing & credential hiding**: confined sessions run under `bubblewrap` + a `systemd` user 
> L67: |DSH `>= 0.3.0-rc.1`|npm `latest` is `0.3.0-rc.3` (checked 2026-12-18), which satisfies the floor; a `dsh --version

## 星数曲线

```mermaid
xychart-beta
    title "Big-Dao/dsh-plugin-wsl-env 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 27
    line [13, 14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 26]
```

2026-11-26 13 → 2026-12-25 26（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d6b27df8946a` · [字段定义](../../DATASET.md)*
