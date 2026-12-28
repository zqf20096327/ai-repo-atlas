# Big-Dao/dsh-plugin-wsl-env

⭐ 27 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Big-Dao/dsh-plugin-wsl-env) · [官网](https://github.com/Big-Dao/dsh-plugin-wsl-env#readme) · 组织维护 · 中文 README

**让 DeepSeek Harness 桌面端在 WSL 发行版内执行命令与文件操作的插件**

dsh-plugin-wsl-env 是 DeepSeek Harness（DSH）桌面应用的插件：UI 与模型调用留在 Windows，shell 命令、文件读写、搜索与 GUI 终端路由进 WSL 2 发行版的登录 shell 与 ext4，经单一 wsl.exe stdio 管道通信，不装常驻服务、不开监听端口。沙箱用发行版内 bubblewrap（含 systemd 用户作用域，缺失时回退逐命令隔离并失败关闭），支持 denyReads、socket/network 隔离，侧边栏提供策略卡、诊断与健康检查。面向在 Windows 桌面编码代理中开发 WSL 2 仓库的开发者。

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

- 命令与文件在发行版 ext4 内直接执行，避免 9p 共享开销
- bubblewrap 内核级沙箱与凭据隔离，缺失时失败关闭
- 侧边栏 Policy Card 切换 Standard/Balanced/Strict 沙箱姿态并可一键安装 bubblewrap
- 零守护进程、零开放端口，经 wsl.exe stdio 管道通信

## 适用场景

- 在 Windows 的 DSH 桌面应用中打开并开发 WSL 2 发行版里的仓库
- 让编码代理的 shell 命令运行在 POSIX 登录 shell 而非 PowerShell
- 对代理会话做内核级沙箱隔离并隐藏 .ssh/.env 等敏感文件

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
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 12 --> 28
    line [13, 14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 27, 27]
```

2026-11-29 13 → 2026-12-28 27（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8ef0f8396627` · [字段定义](../../DATASET.md)*
