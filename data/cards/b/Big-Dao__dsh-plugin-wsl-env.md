# Big-Dao/dsh-plugin-wsl-env

⭐ 27 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Big-Dao/dsh-plugin-wsl-env) · [官网](https://github.com/Big-Dao/dsh-plugin-wsl-env#readme) · 组织维护 · 中文 README

**让 Windows 端 DeepSeek Harness 桌面应用在 WSL 发行版内执行命令与文件操作**

DSH 桌面应用的 WSL 环境插件：UI 与模型调用留在 Windows，命令、文件与搜索路由进 WSL 发行版，经单一 wsl.exe stdio 管道通信，不安装守护进程、不开放端口。用 bubblewrap（缺失时失败关闭）在发行版内做沙箱，支持 denyReads、socket/网络隔离；内置静态 musl 常驻代理直接读写 ext4，避免 9p 共享开销。前置要求 Windows 10/11 + WSL2 + DSH ≥ 0.4.0-alpha.1，systemd 与 inotify-tools 为可选增强。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令与文件在发行版 ext4 内本地执行，绕过 9p 共享开销
- bubblewrap 内核级沙箱 + 凭据隔离，缺失 bwrap 时失败关闭
- 侧边栏策略卡切换 Standard/Balanced/Strict 姿态与 denyReads 规则
- 单 stdio 管道通信，零守护进程、零开放端口

## 适用场景

- 在 Windows 桌面 coding agent 中打开 WSL 发行版内的项目目录
- 避免 PowerShell 与 POSIX shell 的命令/路径不匹配问题
- 对 WSL 工作区施加内核沙箱并隐藏 .ssh/.env 等敏感文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run the Windows DeepSeek Harness desktop app natively inside WSL 2** — commands, files, and the GUI terminal execu
> L52: 1. **Add the plugin**: open **Plugins → Add plugin**, enter `dsh-plugin-wsl-env`, and enable it. (Also indexed on D

## 星数曲线

```mermaid
xychart-beta
    title "Big-Dao/dsh-plugin-wsl-env 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 28
    line [13, 14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 27, 27]
```

2026-11-28 13 → 2026-12-27 27（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9400db90dd4e` · [字段定义](../../DATASET.md)*
