# Big-Dao/dsh-plugin-wsl-env

⭐ 30 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Big-Dao/dsh-plugin-wsl-env) · [官网](https://github.com/Big-Dao/dsh-plugin-wsl-env#readme) · 组织维护 · 中文 README

**让 DeepSeek Harness 编码代理在 WSL 发行版内原生运行的插件**

DSH（DeepSeek Harness）桌面应用的插件：UI 与模型调用留在 Windows，shell 命令、文件读写与搜索经一条 wsl.exe stdio 管道路由进 WSL 2 发行版，直接读写 ext4，绕过 9p 共享开销；沙箱用发行版内的 bubblewrap + systemd user scope 实现，支持 denyReads、socket/network 隔离与图形化 Policy Card；无内置守护进程、无开放端口，附健康诊断工具（dsh-wsl-doctor）与版本兼容表。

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

- 命令与文件在发行版内执行，消除 9p 跨界 I/O 开销（附基准数据）
- 发行版内 bubblewrap 沙箱与凭据隔离，缺失时 fail closed
- 图形化 Policy Card 切换 Standard/Balanced/Strict 策略与可写根目录
- 零守护进程安装、零开放端口，通过单一 stdio 管道通信

## 适用场景

- 在 Windows 上用 DSH 桌面应用开发 WSL 2 里的仓库
- 让编码代理生成 POSIX 命令而非 CMD/PowerShell
- 为代理会话加上内核级沙箱与 .ssh/.env 读取屏蔽

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run the Windows DeepSeek Harness desktop app natively inside WSL 2** — commands, files, and the GUI terminal execu
> L52: 1. **Add the plugin**: open **Plugins → Add plugin**, enter `dsh-plugin-wsl-env`, and enable it. (Also indexed on D
> L71: |DSH `>= 0.4.1-alpha.1`|Plugin prerelease `0.48.0-alpha.3` (`@next`) targets DSH `>= 0.4.1-alpha.1` (checked 2026-1

## 星数曲线

```mermaid
xychart-beta
    title "Big-Dao/dsh-plugin-wsl-env 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 31
    line [14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 27, 30, 30]
```

2026-12-03 14 → 2027-01-02 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `86346d3068e8` · [字段定义](../../DATASET.md)*
