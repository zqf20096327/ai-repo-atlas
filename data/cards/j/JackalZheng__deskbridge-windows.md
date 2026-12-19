# JackalZheng/deskbridge-windows

⭐ 35 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JackalZheng/deskbridge-windows) · 个人维护

**为 Windows 用户提供非官方 Muse 桌面应用与本地桥接，控制自己电脑**

Windows 上运行 Meta Muse 个人 AI agent 的非官方桌面应用（WebView2 承载），并附带本地 bridge：Muse 可管理文件、运行程序与脚本、驱动 DaVinci Resolve，通信仅经 loopback 与 Tailscale 私有网络。Bridge 绑定 127.0.0.1 与 Tailscale 地址、拒绝外部 peer，调用需 token，带审计日志与暂停开关。提供 Releases 页预编译 zip（未签名），也可从源码构建；由 Muse Desktop for Windows（Tré Shepard）的 MIT 许可 fork 更名而来。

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

- 非官方 Muse 桌面应用填补 Meta 无 Windows 官方应用的空白
- 本地 bridge 支持 Muse 管理文件、运行程序、驱动 DaVinci Resolve
- 仅绑定 loopback 与 Tailscale 网段，token 鉴权与审计日志
- Setup 窗口一键安装 Tailscale 与 OpenSSH Server

## 适用场景

- 让 Muse agent 在自己的 Windows 电脑上整理文件、执行脚本
- 通过语音或对话驱动 DaVinci Resolve 做剪辑自动化
- 在外出时经 Tailscale 私有网络访问家中电脑上的 Muse

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An unofficial desktop app for Muse (Meta's personal AI agent) on Windows, plus a local **bridge** that lets your Mus
> L5: Meta ships Muse apps for Mac, iOS, and Android, but (as of December 2026) there is no official Windows app. Windows 
> L46: - **Who can connect.** The bridge binds only to `127.0.0.1` and the PC's own Tailscale addresses (`100.64.0.0/10`),

## 星数曲线

```mermaid
xychart-beta
    title "JackalZheng/deskbridge-windows 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 37
    line [9, 10, 17, 20, 28, 29, 30, 32, 33, 34, 35]
```

2026-12-05 9 → 2026-12-19 35（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9b5ff081ac41` · [字段定义](../../DATASET.md)*
