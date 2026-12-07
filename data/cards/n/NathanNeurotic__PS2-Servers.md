# NathanNeurotic/PS2-Servers

⭐ 46 · Python · AFL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/NathanNeurotic/PS2-Servers) · [官网](https://nathanneurotic.github.io/PS2-Servers/) · 个人维护

**为 PS2 网络自制软件运行游戏与文件服务器的多平台工具**

为支持网络加载的 PlayStation 2 自制软件运行游戏与文件服务器，提供 UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD 等协议模式。发行形态包括 Tkinter 桌面启动器、终端运行的 Core、面向路由器/NAS/树莓派的 Go 语言 Edge 服务，以及 Android 5.0+ 原生应用。桌面版附带可搜索的 SQLite 游戏库、镜像导入与光盘 ID 读取、封面 PNG 转换和 RetroAchievements 支持。通过 GitHub Releases 分发打包二进制、APK 与 Docker 镜像，也可从源码运行。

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

- 支持 UDPFS、SMBv1/v2/v3、HTTP、NFSv4、UDPBD 七种服务器模式
- 提供 Windows/Linux/macOS 桌面版、Core、Go Edge 服务与 Android APK 四种形态
- 桌面版含 SQLite 游戏目录、ISO/CSO/ZSO/CHD 导入与光盘 ID 读取
- 提供 Docker 镜像（ghcr.io）覆盖 Linux amd64/arm64

## 适用场景

- 通过局域网向 OPL/NHDDL/Neutrino 等 PS2 加载器提供游戏文件
- 在树莓派、路由器或 NAS 等无头设备上运行游戏服务器
- 在 Android 手机上通过热点或 USB 网络共享为 PS2 供游戏并联网
- 整理本地 PS2 镜像库并生成 RiptOPL 配置

## 场景标签

 · 领域:游戏/网络工具

## 证据(README 行号)

> L16: PS2 Servers runs game and file servers for network-capable PlayStation 2
> L17: homebrew. **Desktop** provides a Tkinter launcher; **Core** runs the same Python
> L144: |Docker or Unraid (Linux amd64/arm64)|Core image `ghcr.io/nathanneurotic/ps2-servers` (every server, CHD included)

## 星数曲线

```mermaid
xychart-beta
    title "NathanNeurotic/PS2-Servers 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07"]
    y-axis "stars" 27 --> 47
    line [28, 34, 36, 37, 38, 39, 41, 42, 43, 46, 46]
```

2026-11-07 28 → 2026-12-07 46（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `6f453a89dfe7` · [字段定义](../../DATASET.md)*
