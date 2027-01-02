# NathanNeurotic/PS2-Servers

⭐ 53 · Python · AFL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 网络自制软件提供 SMB/UDPFS/UDPBD/NFS 等游戏与文件服务器**

面向支持网络加载的 PlayStation 2 自制软件，运行游戏与文件服务器。提供四个版本：Desktop（Tkinter 启动器）、Core（终端运行同一批 Python 服务器）、Edge（面向路由器/NAS/树莓派的 Go 服务器）、Android（Android 5.0+ 原生 APK）。支持 UDPFS、SMBv1/v2/v3、HTTP、NFS 4.0、UDPBD 协议，另有 RetroAchievements、实验性网络手柄、SQLite 游戏库管理与封面转换。提供 Windows/Linux/macOS/Android 安装包、Docker 镜像与源码运行方式；PS2 端需加载器本身支持对应协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AFL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种游戏/文件服务器模式：UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD
- Desktop/AppImage/APK/Docker 镜像多平台分发，Core 无需桌面会话
- SQLite 游戏库：扫描、批量导入、光盘 ID 检查、8-bit PNG 封面转换
- 应用内更新机制，校验 SHA-256 后覆盖安装

## 适用场景

- 给 PS2 上的 OPL/RiptOPL/Neutrino 等加载器提供局域网游戏服务器
- 在 Android 手机上通过热点或 USB 网络共享运行游戏服务器
- 在路由器、NAS 或树莓派上部署 Edge 无头服务器
- 整理本地 PS2 镜像库并生成封面与配置文件

## 场景标签

 · 领域:游戏/网络服务器工具

## 证据(README 行号)

> L16: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L25: |Mode|Default port|Use|
> L146: Packaged Desktop includes Python; a separate Python installation is unnecessary.

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 42 --> 54
    line [43, 46, 49, 50, 51, 52, 53, 53]
```

2026-12-04 43 → 2027-01-02 53（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bf9ee5a15757` · [字段定义](../../DATASET.md)*
