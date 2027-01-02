# JackalZheng/deskbridge-windows

⭐ 39 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JackalZheng/deskbridge-windows) · 个人维护 · 中文 README

**让 Meta Muse 代理经 Tailscale 远程操作 Windows 电脑的桌面壳**

非官方的 Muse（Meta 个人 AI 代理）Windows 桌面应用，以 WebView2 网页外壳承载 muse.ai，附带本机 bridge：token 授权后 Muse 可经 loopback 或 Tailscale 私有网络调用 /exec/* 端点，执行 shell/脚本、批量处理文件并驱动 DaVinci Resolve，支持无人值守运行。提供 Releases 预构建 zip（x64/ARM64）与源码构建；官方 Windows app 负责聊天与 GUI 逐项核准，本项目补足命令执行能力，两者可并存。安全模型为全有全无 token、绑定 127.0.0.1 与 Tailscale 地址、稽核日志与暂停开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 bridge 提供 /exec/* 完整远程执行（脚本、程式、批次檔案），token 授权后可无人值守运行
- 仅绑定 127.0.0.1 与 Tailscale 地址（100.64.0.0/10），拒绝局域网与浏览器来源
- Setup 窗口一键安装 Tailscale 并为 Muse 配置 OpenSSH Server
- 提供 DaVinci Resolve 免费版 Lua 脚本集成

## 适用场景

- 让 Muse 代理在我不在场时跑脚本、批量处理文件
- 通过 Muse 远程操控 DaVinci Resolve 做剪辑自动化
- 在私有 Tailscale 网络内安全地把电脑操作交给 AI 代理

## 场景标签

`AI 助手` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: 非官方的 Muse（Meta 的個人 AI 代理）Windows 桌面 app，並附帶一個本機 **bridge**，讓你的 Muse 透過只有你能控制的私人網路操作你自己的電腦：管理檔案、執行程式和腳本，以及操控 DaVinci 
> L29: |操作電腦|GUI 點按，逐項核准|`/exec/*` 完整遠端執行（腳本、程式、批次檔案）|

## 星数曲线

```mermaid
xychart-beta
    title "JackalZheng/deskbridge-windows 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 42
    line [9, 10, 17, 20, 28, 29, 30, 32, 33, 34, 35, 36, 37, 38, 39, 39]
```

2026-12-05 9 → 2027-01-02 39（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c8279539e2b5` · [字段定义](../../DATASET.md)*
