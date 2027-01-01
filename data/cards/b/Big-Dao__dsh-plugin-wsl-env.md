# Big-Dao/dsh-plugin-wsl-env

⭐ 30 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Big-Dao/dsh-plugin-wsl-env) · [官网](https://github.com/Big-Dao/dsh-plugin-wsl-env#readme) · 个人维护 · 中文 README

**让 DeepSeek Harness 桌面应用在 WSL 发行版内执行命令与文件操作的插件**

面向使用 Windows 桌面版 DeepSeek Harness（DSH）开发 WSL 2 仓库的用户：插件通过单个 wsl.exe stdio 管道把 shell 命令、文件读写和 GUI 终端路由到发行版内部（ext4），UI 与模型调用留在 Windows。内置静态 musl 常驻代理直接读写 ext4；沙箱用发行版内的 bubblewrap + systemd 用户作用域实现，支持 denyReads、socketIsolation、networkIsolation，缺失时回退到逐命令隔离并 fail-closed。提供侧边栏策略卡片、诊断面板与 npx 预检命令；无守护进程、无开放端口。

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

- 命令/文件/GUI 终端在发行版 ext4 内执行，UI 留在 Windows
- bubblewrap + systemd 内核级沙箱，支持 denyReads 与网络隔离
- 零守护进程、零开放端口，经单条 wsl.exe stdio 管道通信
- 侧边栏 Policy Card 切换沙箱策略并一键安装 bubblewrap

## 适用场景

- 在 Windows 上用 DSH 桌面应用开发 WSL 2 内的代码仓库
- 让编码 agent 的命令运行在 POSIX shell 而非 CMD/PowerShell
- 需要对 agent 会话做内核级沙箱与凭据隔离

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run the Windows DeepSeek Harness desktop app natively inside WSL 2** — commands, files, and the GUI terminal execu
> L24: - **In-distro kernel sandboxing & credential hiding**: confined sessions run under `bubblewrap` + a `systemd` user 
> L52: 1. **Add the plugin**: open **Plugins → Add plugin**, enter `dsh-plugin-wsl-env`, and enable it. (Also indexed on D

## 星数曲线

```mermaid
xychart-beta
    title "Big-Dao/dsh-plugin-wsl-env 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 31
    line [14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 27, 30, 30]
```

2026-12-02 14 → 2027-01-01 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f5eadc6b5065` · [字段定义](../../DATASET.md)*
